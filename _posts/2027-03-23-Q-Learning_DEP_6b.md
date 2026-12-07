# Comparing learning rules and recovering group differences: WSLS, Q-learning, and a hierarchical model

In the previous post, I argued that a parameter estimate is easier to interpret once we know how well it can be recovered. Here I want to ask two related questions. First, does Q-learning predict the choices better than a simpler win–stay/lose–shift rule? Second, if Q-learning really did generate the choices, could a hierarchical model recover a group difference with 50 simulated controls, 50 simulated patients, and 200 trials per person?

The distinction matters. *Model recovery* asks whether a comparison procedure can identify the rule that generated the data. *Parameter recovery* asks whether, once we specify a model, we can estimate the quantities that generated the behaviour. A model can predict better than its competitor while still giving imprecise parameter estimates. And a parameter can be recoverable in simulations where we already know the generating model, even if the two rules are hard to distinguish from choices alone.

I’ll start with a comparison on one simulated sequence. That shows how the scoring works and where the models differ. It does not, by itself, tell us how often we would recover the right model or the right group difference.

## Win–stay/lose–shift: a model without values

Win–stay/lose–shift (WSLS) uses only the previous trial. After a reward, it repeats the previous action with probability `p_stay`. After no reward, it switches with probability `p_shift`. Neither probability is fixed or required to be high. The model estimates the two tendencies separately, so a strong tendency to stay after a win does not imply a strong tendency to switch after a loss.

The contrast with Q-learning is in what the model remembers. Suppose an agent chooses arm 1 several times, gets mostly rewards, and then has one unrewarded trial. WSLS treats that last trial the same way it treats any unrewarded choice of arm 1. Q-learning can still favour arm 1: the most recent outcome lowers its estimated value, but it does not erase the earlier rewards. The most informative trials are the ones where that longer history changes what the two models predict.

The Stan implementation scores trials 2 through $N$. There is no previous action or outcome on trial 1, so WSLS does not score that choice. It does, however, use the action and reward from trial 1 to predict trial 2. In the likelihood, a `1` means the agent followed the relevant part of the rule: it stayed after a reward or switched after no reward.

``` r
library(rstan)
library(dplyr)
library(ggplot2)
library(loo)

stan_model_wsls <- '
data {
  int<lower=2> N;
  array[N] int<lower=1, upper=2> A;
  array[N] int<lower=0, upper=1> R;
}
parameters {
  real<lower=0, upper=1> p_stay;
  real<lower=0, upper=1> p_shift;
}
model {
  p_stay ~ beta(1, 1);
  p_shift ~ beta(1, 1);

  for (n in 2:N) {
    if (R[n - 1] == 1) {
      target += bernoulli_lpmf((A[n] == A[n - 1]) | p_stay);
    } else {
      target += bernoulli_lpmf((A[n] != A[n - 1]) | p_shift);
    }
  }
}
generated quantities {
  vector[N - 1] log_lik;

  for (n in 2:N) {
    if (R[n - 1] == 1) {
      log_lik[n - 1] =
        bernoulli_lpmf((A[n] == A[n - 1]) | p_stay);
    } else {
      log_lik[n - 1] =
        bernoulli_lpmf((A[n] != A[n - 1]) | p_shift);
    }
  }
}
'

# sim_data is the single-agent simulation from the previous post.
wsls_data <- list(
  N = length(sim_data$actions),
  A = as.integer(sim_data$actions),
  R = as.integer(sim_data$rewards)
)

fit_wsls <- stan(
  model_code = stan_model_wsls,
  data = wsls_data,
  iter = 2000, warmup = 1000, chains = 4, seed = 42
)

print(fit_wsls, pars = c("p_stay", "p_shift"))
```

### What the prediction plot can tell us

For each scored trial, I calculate the probability of choosing arm 1 given the previous observed action and reward. For example, after a rewarded choice of arm 2, the predicted probability of choosing arm 1 is `1 - p_stay`. After an unrewarded choice of arm 2, it is `p_shift`. The plot puts all four combinations of previous action and reward on the same scale: the probability of choosing arm 1.

I average these probabilities in windows of 50 trials and compare them with the observed proportion of arm 1 choices in the same windows. The last window is kept even if it has fewer than 50 trials.

``` r
wsls_draws <- rstan::extract(fit_wsls)
p_stay_hat <- mean(wsls_draws$p_stay)
p_shift_hat <- mean(wsls_draws$p_shift)

trial <- seq.int(2L, wsls_data$N)
previous_arm1 <- wsls_data$A[trial - 1L] == 1L
previous_reward <- wsls_data$R[trial - 1L] == 1L

p_arm1 <- ifelse(
  previous_reward,
  ifelse(previous_arm1, p_stay_hat, 1 - p_stay_hat),
  ifelse(previous_arm1, 1 - p_shift_hat, p_shift_hat)
)

wsls_binned <- tibble(
  trial = trial,
  bin = (trial - 2L) %/% 50L,
  predicted = p_arm1,
  observed = as.integer(wsls_data$A[trial] == 1L)
) |>
  group_by(bin) |>
  summarise(
    midpoint = mean(trial),
    predicted = mean(predicted),
    observed = mean(observed),
    .groups = "drop"
  )

ggplot(wsls_binned, aes(x = midpoint)) +
  geom_line(aes(y = predicted, colour = "Predicted")) +
  geom_line(
    aes(y = observed, colour = "Observed"), linetype = "dashed"
  ) +
  geom_point(aes(y = observed, colour = "Observed")) +
  scale_y_continuous(limits = c(0, 1)) +
  labs(
    x = "Trial (window midpoint)",
    y = "Proportion choosing arm 1",
    colour = NULL
  ) +
  theme_minimal()
```

This is an in-sample, one-step-ahead check. The model gets the actual previous choice and reward, and its parameters were estimated using the whole sequence. It never has to generate a sequence of choices on its own.

Binning also hides trial-level errors. If the agent chooses arm 1 half the time in a window, a model can match that average while assigning its highest probabilities to the wrong trials. I use the plot to spot stretches where the model consistently over- or underpredicts arm 1 choices. Close agreement is reassuring at that level, but it is not evidence that the agent used WSLS.

## Which model predicts better?

Before comparing the models, they need to score the same choices. In my original code, Q-learning assigned probability 0.5 to the first observed choice because both arms started with equal values. WSLS put a zero in the first entry of its log-likelihood vector. That zero was meant to say “not scored,” but a log probability of zero means a probability of 1. Including it gives WSLS an artificial advantage of about 0.69 log units.

The fix is to score trials 2 through $N$ in both models. Q-learning still updates its values after trial 1. Dropping the *score* does not mean dropping the *experience*.

The code below assumes that `fit_q` comes from the same sequence and that its log-likelihood columns are in trial order. If an older fit stores all $N$ contributions, including trial 1, the code removes the first column. The dimensions check catches a mismatch in the number of scored trials; it cannot tell whether the fits used the same sequence.

``` r
log_lik_q <- extract_log_lik(fit_q, parameter_name = "log_lik")
log_lik_wsls <- extract_log_lik(
  fit_wsls, parameter_name = "log_lik"
)

if (ncol(log_lik_q) == wsls_data$N) {
  log_lik_q <- log_lik_q[, -1L, drop = FALSE]
}

stopifnot(
  ncol(log_lik_q) == wsls_data$N - 1L,
  ncol(log_lik_wsls) == wsls_data$N - 1L
)

loo_q <- loo(log_lik_q)
loo_wsls <- loo(log_lik_wsls)

print(loo_q)
print(loo_wsls)
loo_compare(Q_learning = loo_q, WSLS = loo_wsls)
```

`loo_compare()` reports differences in estimated expected log predictive density, a score that rewards a model for assigning higher probability to the choices that actually occurred. The top-ranked model has a difference of zero by convention. I would read the gap alongside its estimated standard error rather than interpreting the ranking on its own. I would also check the Pareto $k$ diagnostics to see whether the approximation is unreliable for any trials.

There is a separate issue that good diagnostics do not fix. The trial-wise calculation removes a choice’s own likelihood contribution, but the observed choice and reward can still enter the history used to score later trials. For WSLS, that information enters the very next prediction. For Q-learning, its effect can carry forward through the value updates. I treat this as a comparison of conditional choice scores, not as a clean test of forecasting future behaviour.

If forecasting is the question, I would fit both models on an earlier block and score a later block in order. With the fitted parameters held fixed, I would score each choice using only the preceding history, then reveal the actual choice and reward and update the history for the next trial. That tests sequential one-step-ahead prediction on a held-out block. It is still different from asking either model to generate the whole block without observing any of it.

### One comparison is not model recovery

For the Q-learning agent with learning rate $\alpha = 0.4$ and inverse temperature $\beta = 5$, a reward can move the chosen arm’s estimated value appreciably. The relatively high inverse temperature makes the agent more likely to choose whichever arm it currently values more. Together, those settings can produce behaviour that looks like win–stay on some trials. But they do not imply lose–shift. If an unrewarded arm still has the higher estimated value, the agent can stay.

At $\alpha = 0.05$, any single outcome changes the estimated value less, so earlier outcomes retain more influence relative to the most recent one. That is precisely the information WSLS discards. At the same time, the lower $\beta = 2$ makes choices less sensitive to value differences, which may make the effect of that longer history harder to see. These two changes pull in different directions. I would not assume in advance which setting makes the models easier to distinguish.

A model-recovery study would simulate many datasets from each rule, fit both candidates to each dataset, and apply the same scoring procedure every time. I would summarize the results in a table with generating models as rows and selected models as columns, with a way to flag close comparisons. Simulating from both rules matters: Q-learning winning on one Q-learning dataset does not tell me whether the same procedure would also favour Q-learning when WSLS generated the choices.

## Can a hierarchical model recover a group difference?

The group question starts by assuming Q-learning generated the choices. The design has 50 simulated controls and 50 simulated patients, each completing 200 trials. The group labels are just labels in the simulation. The point is to ask whether a known difference in the generating parameters can be recovered under this design, not to make a claim about a patient population.

A hierarchical model estimates participant-level parameters and group-level distributions together. This gives *partial pooling*: a participant’s estimates reflect their own choices as well as what the model learns about their group. When a participant’s choices do not pin down their parameters, the group distribution has more influence on their estimates. That can help stabilize individual estimates, but it does not guarantee that the group contrast is well estimated. The contrast is what I would check directly.

### Define the contrast before looking at the fit

Suppose I simulate a difference in learning rate while keeping the generating inverse-temperature distributions the same across groups. For each posterior draw, I would calculate the patient-minus-control learning-rate contrast and compare that distribution with the known generating difference. I would also look at the inverse-temperature contrast. If the fit suggests a group difference in a parameter whose generating distribution was the same in both groups, that is worth investigating rather than treating as a second finding.

The scale matters here. If the model represents learning rates on a logit scale, a difference between the two group locations on that scale is not a difference in mean learning rates on the original 0–1 scale. If the question is about mean learning rates, I would calculate each group’s implied mean on the original scale for each posterior draw, averaging over its participant-level distribution, and then subtract the two means. The fitted and generating contrasts should refer to the same quantity.

There is also a distinction between the difference I build into the two group distributions and the difference between the true participant parameters in one simulated sample. With 50 draws per group, those need not coincide. I would use the generating population contrast to assess recovery of the group-level effect. If I wanted to know how well the model recovered the particular sample, I would compare against the realized participant-level contrast separately.

### What would count as recovery?

For one simulated dataset, I would show where the posterior for the group contrast sits relative to the generating value and how wide it is. An interval can include the true value and still be too wide to distinguish a meaningful difference from no difference. Conversely, one close estimate does not tell me how well the procedure would work on another sample.

Across repeated simulations, I would look at three things: whether the estimated contrast is systematically too large or too small, how precise the estimates are, and how often the credible intervals contain the generating value. I would include a no-difference condition as well. If the model often yields a clear-looking contrast when no group difference was simulated, I would be less inclined to trust an apparent success in the nonzero condition.

Individual and group recovery are worth reporting separately. The group contrast might be estimated reasonably well even when some participants’ learning rates remain uncertain. The reverse is also possible in practice: a model might estimate individual parameters well enough to describe behaviour but still leave a small group difference unresolved. The relevant comparison is the uncertainty in the quantity I intend to interpret.

This section lays out the recovery analysis; it does not report its outcome. The single-agent fits above cannot show whether 50 participants per group and 200 trials per person are enough. That depends on the generating difference, how much participants vary within each group, and how informative the choices are about the parameters.

## Conclusion

WSLS is useful here because it asks how much of the choice sequence can be predicted from just the previous action and outcome. When it and Q-learning disagree, we can ask whether the longer reward history improves predictions. The binned plot shows where the simple rule tracks the average choice rate. The trial-level comparison asks a sharper question, provided both models score the same trials and we are explicit about what the scores do—and do not—measure.

The hierarchical analysis asks something narrower: if Q-learning is the right account, can this design recover a known group difference? A predictive win on one sequence does not answer that question. Neither does a posterior contrast from one simulated sample tell us how often we would recover the effect. For the first claim, I would want repeated simulations from both learning rules. For the second, I would want repeated group simulations with known contrasts, including zero. Keeping the two checks separate makes it clearer what the data support and what still rests on the model assumptions.

## Code

``` r
stan_model_2='
data {
  int<lower=1> N;
  int<lower=1, upper=2> A[N];  // Actions
  int<lower=0, upper=1> R[N];  // Rewards
}

parameters {
  real<lower=0, upper=1> p_stay;   // Prob. of repeating action after reward
  real<lower=0, upper=1> p_shift;  // Prob. of switching action after no reward
}

model {
  p_stay ~ beta(1, 1);
  p_shift ~ beta(1, 1);

  for (n in 2:N) {
    if (R[n - 1] == 1) {
      target += bernoulli_lpmf(A[n] == A[n - 1] ? 1 : 0 | p_stay);
    } else {
      target += bernoulli_lpmf(A[n] != A[n - 1] ? 1 : 0 | p_shift);
    }
  }
}

generated quantities {
  vector[N] log_lik;

  for (n in 1:N) {
    if (n == 1) {
      log_lik[n] = 0;  // undefined for first trial
    } else {
      if (R[n - 1] == 1) {
        log_lik[n] = bernoulli_lpmf(A[n] == A[n - 1] ? 1 : 0 | p_stay);
      } else {
        log_lik[n] = bernoulli_lpmf(A[n] != A[n - 1] ? 1 : 0 | p_shift);
      }
    }
  }
}
'


stan_data <- list(
  N = length(sim_data$actions),
  A = sim_data$actions,
  R = as.integer(sim_data$rewards)
)

# Fit Q-learning model
fit_wsls <- stan(  model_code = stan_model_2, data = stan_data,
              iter = 2000, warmup = 1000, chains = 4, seed = 42)

summary(fit_wsls)

wsls_post <- rstan::extract(fit_wsls)
p_stay_hat <- mean(wsls_post$p_stay)
p_shift_hat <- mean(wsls_post$p_shift)

predict_wsls <- function(p_stay, p_shift, actions, rewards) {
  N <- length(actions)
  probs <- numeric(N)
  probs[1] <- 0.5  # No previous trial to inform the first choice
  
  for (i in 2:N) {
    if (rewards[i - 1] == 1) {
      # If rewarded, probability of repeating last action
      probs[i] <- if (actions[i - 1] == 1) p_stay else 1 - p_stay
    } else {
      # If not rewarded, probability of switching
      probs[i] <- if (actions[i - 1] == 1) 1 - p_shift else p_shift
    }
  }
  probs
}

predicted_probs_wsls <- predict_wsls(p_stay_hat, p_shift_hat, sim_data$actions, sim_data$rewards)


df_wsls <- data.frame(
  Trial = 1:length(predicted_probs_wsls),
  Predicted = predicted_probs_wsls,
  Actual = as.numeric(sim_data$actions == 1)
)

library(dplyr)

df_binned_wsls <- df_wsls %>%
  mutate(Bin = cut(Trial, breaks = seq(0, length(Trial), by = 50), include.lowest = TRUE)) %>%
  group_by(Bin) %>%
  summarise(
    BinMid = mean(Trial),
    PredictedProb = mean(Predicted),
    ActualProb = mean(Actual)
  )

library(ggplot2)

ggplot(df_binned_wsls, aes(x = BinMid)) +
  geom_line(aes(y = PredictedProb), color = "blue", size = 1.2) +
  geom_point(aes(y = ActualProb), color = "red", size = 2) +
  geom_line(aes(y = ActualProb), color = "red", linetype = "dashed", size = 1) +
  labs(
    title = "WSLS Model Predictions vs. Actual Behavior (Binned)",
    x = "Trial (Binned)", y = "Probability of Choosing Action 1"
  ) +
  theme_minimal() +
  scale_y_continuous(limits = c(0, 1))

# Compare models using LOO
library(loo)

log_lik_q <- extract_log_lik(fit_q)
log_lik_wsls <- extract_log_lik(fit_wsls)

loo_q <- loo(log_lik_q)
loo_wsls <- loo(log_lik_wsls)

loo_compare(loo_q, loo_wsls)
```
