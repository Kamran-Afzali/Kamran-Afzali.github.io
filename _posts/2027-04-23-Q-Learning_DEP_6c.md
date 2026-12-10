# Can hierarchical Q-learning recover a group difference?

In the previous post, I compared Q-learning with win–stay/lose–shift. The question was whether choices carried enough information to distinguish a model that learns action values from a rule that looks back only one trial. Here I set that question aside and give Q-learning the benefit of the doubt: it generates the data, and it is also the model I fit. Can I recover a group difference even under those conditions?

I simulate 50 participants per group, each completing 200 trials of a two-armed bandit. The groups differ in both learning rate and inverse temperature. The main quantity I want to recover is not every participant’s parameter, but the difference between the two groups’ average parameters. Those are different targets: an individual estimate can be noisy even when the group contrast is reasonably well constrained.

The clinical framing is hypothetical. The two groups are labelled control and depression in the simulation, but the parameter differences are inputs I chose, not claims about depression.

## 1. Simulating two groups on the same task

Each participant starts with both arm values at zero. On each trial, they choose an arm, receive a binary reward, and update the value of the arm they chose:

$$
Q_{t+1}(a_t)
=
Q_t(a_t) + \alpha_s \bigl[r_t - Q_t(a_t)\bigr].
$$

The learning rate $\alpha_s$ determines how much the new outcome changes the estimate. The inverse temperature $\beta_s$ determines how strongly the difference between the two estimated values affects choice. A larger $\beta_s$ makes the participant more likely to choose the arm they currently value more. It does not make them learn that value faster.

Both groups face the same task: arm 1 pays out with probability 0.70, and arm 2 with probability 0.30. What differs is the distribution of parameters across participants. I draw learning rates on the logit scale and inverse temperatures on the log scale:

$$
\begin{aligned}
\operatorname{logit}(\alpha_s)
  &\sim \mathcal{N}(\mu_{\alpha,g}, \sigma_{\alpha,g}^{2}),\\
\log(\beta_s)
  &\sim \mathcal{N}(\mu_{\beta,g}, \sigma_{\beta,g}^{2}).
\end{aligned}
$$

| Generating parameter                     |   Control |  Depression |
|------------------------------------------|----------:|------------:|
| Learning-rate location, logit scale      |     −0.20 |       −0.60 |
| Learning-rate SD, logit scale            |      0.50 |        0.60 |
| Inverse-temperature location, log scale  | $\log(4)$ | $\log(2.5)$ |
| Inverse-temperature SD, log scale        |      0.35 |        0.45 |
| Mean learning rate, original scale       |    ≈ 0.45 |      ≈ 0.36 |
| Mean inverse temperature, original scale |    ≈ 4.25 |      ≈ 2.77 |

The bottom two rows describe the generating populations, not the particular 50 participants drawn from each one. The distinction matters later. The transforms matter too: for example, exponentiating the location gives the median inverse temperature, not the mean. The mean is $\exp(\mu_{\beta,g} + \sigma_{\beta,g}^2/2)$.

``` r
library(rstan)
library(dplyr)
library(tibble)
library(bayesplot)

set.seed(1234)
rstan_options(auto_write = TRUE)

n_subj_per_group <- 50L
n_subj <- 2L * n_subj_per_group
n_trials <- 200L

group <- rep(0:1, each = n_subj_per_group)
# 0 = control, 1 = depression

true_mu_alpha <- c(-0.2, -0.6)
true_sigma_alpha <- c(0.5, 0.6)
true_mu_beta <- log(c(4, 2.5))
true_sigma_beta <- c(0.35, 0.45)

alpha_true <- beta_true <- numeric(n_subj)

for (s in seq_len(n_subj)) {
  g <- group[s] + 1L
  alpha_true[s] <- plogis(rnorm(1, true_mu_alpha[g], true_sigma_alpha[g]))
  beta_true[s] <- exp(rnorm(1, true_mu_beta[g], true_sigma_beta[g]))
}

p_reward <- c(0.70, 0.30)
choice <- reward <- matrix(0L, nrow = n_subj, ncol = n_trials)

for (s in seq_len(n_subj)) {
  Q <- c(0, 0)

  for (t in seq_len(n_trials)) {
    logits <- beta_true[s] * Q
    a <- sample.int(2L, size = 1L, prob = exp(logits - max(logits)))
    r <- rbinom(1L, size = 1L, prob = p_reward[a])

    choice[s, t] <- a
    reward[s, t] <- r
    Q[a] <- Q[a] + alpha_true[s] * (r - Q[a])
  }
}
```

## 2. What the hierarchy adds

Fitting a separate model to every participant would give each person 200 trials and no information from anyone else. Fitting one pair of parameters per group would go too far in the other direction: everyone in the group would have the same learning rate and inverse temperature. The hierarchical model sits between those two options. Each person has their own parameters, but those parameters come from a shared group distribution.

This is *partial pooling*. If a participant’s choices do not tell us much about their learning rate, the group distribution has more influence on their estimate. That helps constrain noisy estimates, but it does not make the two parameters easy to separate. For example, when someone almost always picks the better arm, several combinations of learning rate and inverse temperature may produce much the same choice sequence.

The Stan model uses a non-centred parameterisation. Rather than sampling each participant’s transformed parameter directly from their group distribution, it samples a standard-normal offset, scales it by the group SD, and adds the group location. The inverse-logit and exponential transformations then put the parameters on the scales used by the choice model.

I keep the original priors and choice model below. The main change to the data layout is that choices and rewards are indexed by participant and trial rather than stored in a single vector. That makes the order of the updates explicit. The group contrasts also use the group labels directly rather than assuming the first 50 rows are controls.

``` r
stan_code <- '
data {
  int<lower=2> N_subj;
  int<lower=1> N_trials;
  array[N_subj] int<lower=0, upper=1> group;
  array[N_subj, N_trials] int<lower=1, upper=2> choice;
  array[N_subj, N_trials] int<lower=0, upper=1> reward;
}

parameters {
  vector[2] mu_alpha;
  vector[2] mu_beta;
  vector<lower=0>[2] sigma_alpha;
  vector<lower=0>[2] sigma_beta;

  vector[N_subj] alpha_raw;
  vector[N_subj] beta_raw;
}

transformed parameters {
  vector<lower=0, upper=1>[N_subj] alpha;
  vector<lower=0>[N_subj] beta;

  for (s in 1:N_subj) {
    int g = group[s] + 1;
    alpha[s] = inv_logit(mu_alpha[g] + sigma_alpha[g] * alpha_raw[s]);
    beta[s] = exp(mu_beta[g] + sigma_beta[g] * beta_raw[s]);
  }
}

model {
  mu_alpha ~ normal(0, 1);
  mu_beta ~ normal(1, 1);
  sigma_alpha ~ normal(0, 0.5);
  sigma_beta ~ normal(0, 0.5);
  alpha_raw ~ std_normal();
  beta_raw ~ std_normal();

  for (s in 1:N_subj) {
    vector[2] Q = rep_vector(0.0, 2);

    for (t in 1:N_trials) {
      int a = choice[s, t];
      target += categorical_logit_lpmf(a | beta[s] * Q);
      Q[a] += alpha[s] * (reward[s, t] - Q[a]);
    }
  }
}

generated quantities {
  array[N_subj, N_trials] real log_lik;
  array[N_subj, N_trials] int<lower=1, upper=2> y_rep;
  real group_diff_alpha;
  real group_diff_beta;

  {
    vector[2] sum_alpha = rep_vector(0.0, 2);
    vector[2] sum_beta = rep_vector(0.0, 2);
    vector[2] n_group = rep_vector(0.0, 2);

    for (s in 1:N_subj) {
      int g = group[s] + 1;
      vector[2] Q = rep_vector(0.0, 2);

      sum_alpha[g] += alpha[s];
      sum_beta[g] += beta[s];
      n_group[g] += 1;

      for (t in 1:N_trials) {
        int a = choice[s, t];
        log_lik[s, t] = categorical_logit_lpmf(a | beta[s] * Q);
        y_rep[s, t] = categorical_logit_rng(beta[s] * Q);
        Q[a] += alpha[s] * (reward[s, t] - Q[a]);
      }
    }

    group_diff_alpha = sum_alpha[1] / n_group[1] -
                       sum_alpha[2] / n_group[2];
    group_diff_beta = sum_beta[1] / n_group[1] -
                      sum_beta[2] / n_group[2];
  }
}
'

stan_data <- list(
  N_subj = n_subj,
  N_trials = n_trials,
  group = group,
  choice = choice,
  reward = reward
)

fit <- stan(
  model_code = stan_code,
  data = stan_data,
  chains = 4,
  iter = 2000,
  warmup = 1000,
  seed = 1234,
  cores = 4
)

contrast_pars <- c("group_diff_alpha", "group_diff_beta")

print(
  fit,
  pars = c(
    "mu_alpha", "mu_beta", "sigma_alpha", "sigma_beta", contrast_pars
  ),
  probs = c(0.025, 0.5, 0.975)
)

rstan::check_hmc_diagnostics(fit)
mcmc_trace(as.array(fit, pars = contrast_pars))
```

In the likelihood, the model scores the choice *before* using its reward to update the value. That order is easy to miss in a loop, and getting it wrong would let the model use information the participant did not yet have. Before interpreting the contrasts, I check for divergent transitions, look at $\widehat R$ and effective sample sizes, and inspect the contrast trace plots. Those checks tell me whether to trust the posterior computation, not whether the model recovered the truth.

## 3. Comparing the posterior with the right truth

The generated quantities compute the difference between the average participant parameters in the two groups. The sign is **control minus depression**, so a positive contrast means the control group has the higher average.

Because these are contrasts for the participants in this dataset, I compare them with the realised differences in `alpha_true` and `beta_true`. The population learning-rate gap is about 0.09, but I would not use 0.09 as the recovery target for every simulated sample. The 100 parameter draws may produce a somewhat smaller or larger gap before a single choice is made.

``` r
sample_contrast <- function(x) {
  mean(x[group == 0L]) - mean(x[group == 1L])
}

draws <- rstan::extract(fit, pars = contrast_pars)

summarise_recovery <- function(parameter, draws, truth) {
  interval <- quantile(draws, c(0.025, 0.975), names = FALSE)

  tibble(
    parameter = parameter,
    true_sample_difference = truth,
    posterior_mean = mean(draws),
    lower_95 = interval[1],
    upper_95 = interval[2],
    probability_positive = mean(draws > 0),
    interval_contains_truth = interval[1] <= truth && truth <= interval[2]
  )
}

bind_rows(
  summarise_recovery(
    "alpha", draws$group_diff_alpha, sample_contrast(alpha_true)
  ),
  summarise_recovery(
    "beta", draws$group_diff_beta, sample_contrast(beta_true)
  )
)
```

I would read the table in two steps. First, is the posterior centred reasonably close to the known contrast? Second, is the interval narrow enough to say something useful about the size or direction of the difference? A wide interval can contain the truth without telling me much. A posterior concentrated above zero might get the direction right while still overstating the size.

If the question were instead about the difference between the *populations* from which these participants were drawn, I would use the fitted group distributions. For each posterior draw, I would average the inverse-logit over each group’s learning-rate distribution and use the log-normal mean for each group’s inverse temperature. Then I would subtract the two group means. That is not the contrast computed in the Stan code above.

## 4. What the posterior predictions check

The Stan model also generates a replicated choice for each trial, `y_rep`. It draws that choice from the fitted probabilities, but it still updates the values using the **observed** choice and reward. These are one-step predictions conditional on the observed history, not new trajectories through the task. Because the model was fit to the same data, the checks are in-sample.

One useful check is to ask whether the model reproduces how often participants stay after a reward and switch after no reward. This connects back to the previous post without fitting another WSLS model: here, stay and switch rates are summaries of behaviour that the fitted Q-learning model should be able to reproduce. The code below compares observed and replicated rates separately for each group. It pools eligible trials within a group, so the resulting rates are trial-weighted rather than averages of participant-specific rates.

``` r
set.seed(1235)
y_rep <- rstan::extract(fit, pars = "y_rep")$y_rep
draw_ids <- sample.int(dim(y_rep)[1], min(200L, dim(y_rep)[1]))

later <- 2:n_trials
earlier <- later - 1L

transition_rates <- function(next_choice, previous_choice, previous_reward) {
  same <- next_choice == previous_choice

  c(
    stay_after_reward = mean(same[previous_reward == 1L]),
    switch_after_no_reward = mean(!same[previous_reward == 0L])
  )
}

bind_rows(lapply(0:1, function(g) {
  rows <- which(group == g)
  previous_choice <- choice[rows, earlier, drop = FALSE]
  previous_reward <- reward[rows, earlier, drop = FALSE]

  observed <- transition_rates(
    choice[rows, later, drop = FALSE], previous_choice, previous_reward
  )

  replicated <- vapply(
    draw_ids,
    function(d) {
      transition_rates(
        y_rep[d, rows, later], previous_choice, previous_reward
      )
    },
    numeric(2)
  )

  tibble(
    group = c("Control", "Depression")[g + 1L],
    statistic = names(observed),
    observed = unname(observed),
    replicated_median = apply(replicated, 1, median),
    replicated_lower = apply(replicated, 1, quantile, probs = 0.025),
    replicated_upper = apply(replicated, 1, quantile, probs = 0.975)
  )
}))
```

A mismatch would tell me where to look more closely. A match would not show that the model can reproduce how behaviour unfolds over 200 trials. For that, I would simulate a new choice, draw a reward from the selected arm, and feed both simulated outcomes back into the update. A fully simulated sequence could then be compared with the observed data on things like how quickly participants settle on the better arm or how long their runs of repeated choices last.

## Conclusion

This is a best-case recovery exercise in one specific sense: the fitted model has the same learning rule as the model that generated the choices. It is not a test of whether Q-learning explains clinical behaviour, and one simulated dataset cannot establish that 50 participants per group and 200 trials per participant are enough. What a single fit can show is whether the posterior gets close to the known contrasts in this dataset, and how much uncertainty remains.

The next step is to repeat the whole simulation, including drawing new participants each time. I would track bias, interval width, how often the intervals contain the realised contrasts, and how often the posterior puts most of its mass on the correct side of zero. I would also run a no-difference condition to see how often the same analysis produces a directional result when the two generating populations are identical, keeping in mind that their realised sample means can still differ by chance.

The distinction from the previous post is the one worth keeping: model comparison asks whether the task can tell two learning rules apart. Group recovery asks whether, once we commit to a rule, the task can tell us how much the groups differ. Neither result substitutes for the other.

``` r
# ============================================================
# Parameter recovery and Bayesian analysis of clinical RL data
# Hierarchical Q-learning model with Stan + posterior checks
# ============================================================
library(rstan)
library(posterior)
library(bayesplot)
library(tidyverse)
library(MASS)

set.seed(1234)
rstan_options(auto_write = TRUE)
options(mc.cores = parallel::detectCores())

# ------------------------------------------------------------
# 1) Simulate clinical reinforcement learning data
# ------------------------------------------------------------

n_subj_per_group <- 50
n_groups <- 2
n_subj <- n_subj_per_group * n_groups
n_trials <- 200
n_total <- n_subj * n_trials

group <- rep(0:1, each = n_subj_per_group)  # 0 = control, 1 = depressed

# True group-level parameters on unconstrained scale
true_mu_alpha <- c(-0.2, -0.6)
true_sigma_alpha <- c(0.5, 0.6)

true_mu_beta <- c(log(4), log(2.5))
true_sigma_beta <- c(0.35, 0.45)

# Individual parameters
alpha_true <- numeric(n_subj)
beta_true <- numeric(n_subj)

for (s in 1:n_subj) {
  g <- group[s] + 1
  alpha_true[s] <- plogis(rnorm(1, true_mu_alpha[g], true_sigma_alpha[g]))
  beta_true[s] <- exp(rnorm(1, true_mu_beta[g], true_sigma_beta[g]))
}

# Task environment: probabilistic 2-armed bandit
p_rew_arm1 <- 0.70
p_rew_arm2 <- 0.30

subj_id <- integer(n_total)
trial_id <- integer(n_total)
choice <- integer(n_total)
reward <- integer(n_total)

row_idx <- 1
for (s in 1:n_subj) {
  Q <- c(0, 0)
  for (t in 1:n_trials) {
    logits <- beta_true[s] * Q
    probs <- exp(logits - max(logits))
    probs <- probs / sum(probs)
    
    ch <- sample(1:2, size = 1, prob = probs)
    rew <- rbinom(1, size = 1, prob = ifelse(ch == 1, p_rew_arm1, p_rew_arm2))
    pe <- rew - Q[ch]
    Q[ch] <- Q[ch] + alpha_true[s] * pe
    
    subj_id[row_idx] <- s
    trial_id[row_idx] <- t
    choice[row_idx] <- ch
    reward[row_idx] <- rew
    row_idx <- row_idx + 1
  }
}

sim_data <- tibble(
  subj = subj_id,
  trial = trial_id,
  choice = choice,
  reward = reward,
  group = group[subj_id]
)

# ------------------------------------------------------------
# 2) Stan model
# ------------------------------------------------------------

stan_code <- "
data {
  int<lower=1> N_subj;
  int<lower=1> N_trials;
  int<lower=1> N_total;
  int<lower=1> n_subj_per_group;
  array[N_total] int<lower=1,upper=N_subj> subj;
  array[N_total] int<lower=1,upper=2> choice;
  array[N_total] int<lower=0,upper=1> reward;
  array[N_subj] int<lower=0,upper=1> group;
}

parameters {
  vector[2] mu_alpha;
  vector[2] mu_beta;
  vector<lower=0>[2] sigma_alpha;
  vector<lower=0>[2] sigma_beta;

  vector[N_subj] alpha_raw;
  vector[N_subj] beta_raw;
}

transformed parameters {
  vector<lower=0,upper=1>[N_subj] alpha;
  vector<lower=0>[N_subj] beta;

  for (s in 1:N_subj) {
    alpha[s] = inv_logit(mu_alpha[group[s] + 1] + sigma_alpha[group[s] + 1] * alpha_raw[s]);
    beta[s] = exp(mu_beta[group[s] + 1] + sigma_beta[group[s] + 1] * beta_raw[s]);
  }
}

model {
  mu_alpha ~ normal(0, 1);
  mu_beta ~ normal(1, 1);
  sigma_alpha ~ normal(0, 0.5);
  sigma_beta ~ normal(0, 0.5);
  alpha_raw ~ normal(0, 1);
  beta_raw ~ normal(0, 1);

  for (s in 1:N_subj) {
    vector[2] Q = rep_vector(0.0, 2);
    for (t in 1:N_trials) {
      int i = (s - 1) * N_trials + t;
      target += categorical_logit_lpmf(choice[i] | beta[s] * Q);
      Q[choice[i]] += alpha[s] * (reward[i] - Q[choice[i]]);
    }
  }
}

generated quantities {
  vector[N_total] log_lik;
  array[N_total] int<lower=1,upper=2> y_rep;
  real group_diff_alpha;
  real group_diff_beta;

  group_diff_alpha =
    mean(segment(alpha, 1, n_subj_per_group)) -
    mean(segment(alpha, n_subj_per_group + 1, n_subj_per_group));

  group_diff_beta =
    mean(segment(beta, 1, n_subj_per_group)) -
    mean(segment(beta, n_subj_per_group + 1, n_subj_per_group));

  for (s in 1:N_subj) {
    vector[2] Q = rep_vector(0.0, 2);
    for (t in 1:N_trials) {
      int i = (s - 1) * N_trials + t;
      log_lik[i] = categorical_logit_lpmf(choice[i] | beta[s] * Q);
      y_rep[i] = categorical_logit_rng(beta[s] * Q);
      Q[choice[i]] += alpha[s] * (reward[i] - Q[choice[i]]);
    }
  }
}
"

# ------------------------------------------------------------
# 3) Fit model
# ------------------------------------------------------------

stan_data <- list(
  N_subj = n_subj,
  N_trials = n_trials,
  N_total = n_total,
  n_subj_per_group = n_subj_per_group,
  subj = sim_data$subj,
  choice = sim_data$choice,
  reward = sim_data$reward,
  group = group
)

fit <- stan(
  model_code = stan_code,
  data = stan_data,
  chains = 4,
  iter = 2000,
  warmup = 1000,
  seed = 1234,
  cores = parallel::detectCores()
)

print(
  fit,
  pars = c("mu_alpha", "mu_beta", "sigma_alpha", "sigma_beta",
           "group_diff_alpha", "group_diff_beta"),
  probs = c(0.025, 0.5, 0.975)
)

# ------------------------------------------------------------
# 4) Optional posterior summaries
# ------------------------------------------------------------

post_df <- as_draws_df(fit)

post_df %>%
  summarise(
    alpha_diff_mean = mean(group_diff_alpha),
    alpha_diff_q025 = quantile(group_diff_alpha, 0.025),
    alpha_diff_q975 = quantile(group_diff_alpha, 0.975),
    beta_diff_mean  = mean(group_diff_beta),
    beta_diff_q025  = quantile(group_diff_beta, 0.025),
    beta_diff_q975  = quantile(group_diff_beta, 0.975)
  ) %>%
  print()

# Optional traceplots
mcmc_trace(as.array(fit), pars = c("group_diff_alpha", "group_diff_beta"))
```
