# Title
Variance and noise during evaluation of agentic runs

## Overview
This document outlines the design of a protocol built on top of Harbor evaluations for analyzing agentic AI systems. It focuses on quantifying the variance and noise in agent behavior across repeated runs in a single environment, and it describes the statistical methods needed to detect how much noise affects evaluation results.

### Motivation
The evaluation of agentic AI systems is inherently complex because of the stochastic nature of many AI models and the variability introduced by execution environments. Published agent benchmark scores are often compared at differences of a few points, and without an estimate of the noise, readers cannot tell whether those differences are real. This document provides a framework for understanding how noise affects evaluation results, and for the use of statistical tools to measure it.

### Goals
Through repeated runs of one configuration, this study will:
1. Quantify how much a single benchmark score moves between identical runs of the same configuration.
2. Separate that movement into trial noise, task sampling and infrastructure noise.
3. Establish how large a difference between two configurations must be before a paired test can reliably detect it. We express this as the minimum detectable effect for different numbers of trials per task, estimated from the A/A batches described below.
4. If budget allows, show whether the ranking of two configurations depends on the metric used (mean pass rate, pass@k or pass^k), computing each metric for every chosen task.

From these results we will give practical guidance on how many trials per task are needed before a reported improvement can be trusted.

To validate the method, we run an A/A test: the same configuration is run as two independent batches, each with k trials per task (k is set in the Design section), and a paired test is applied to the two batches. A sound analysis should find no difference, and should flag one only at the error rate we choose.

### Scope
This study covers one agent and one model, evaluated on one pinned version of the Terminal-Bench dataset through Harbor, on a single execution environment. The results describe the noise of that setup. They do not show that other agents, models, benchmark versions or execution environments have the same noise, and they do not judge which agent or model is better. Where a second configuration is used, it is only to illustrate how ranking can change with the metric.

## Design

### Configuration under test
- Agent and version: Harbor built-in `terminus-2` (agent version `2.0.0` as shipped with Harbor `0.32.0`).
- Model ID and version: `anthropic/claude-opus-4-1` through the Anthropic API; record provider-returned model metadata per trial when available.
- Harbor version: `0.32.0` (latest stable on 2026-12-28); install with `uv tool install harbor==0.32.0`.
- Dataset and version (pinned): `terminal-bench@2.0` (89 tasks).
- Execution environment: local Docker on macOS arm64; Docker Desktop `29.10.2`; host has 16 GiB RAM; Docker VM must be configured to at least 12 GiB memory and at least 4 CPUs before launch. Current Docker reports 10 CPUs and about 7.75 GiB, so memory must be raised.
- Timeouts, token or step budgets, and sampling settings: use each task's `task.toml` timeouts unchanged (`timeout_multiplier=1.0`). Agent timeout is the per-task `[agent].timeout_sec` (600–12000 s across the dataset; most are 900, 1800, or 3600 s), verifier timeout is `[verifier].timeout_sec`, and environment build timeout is 600 s. Terminus 2 defaults: JSON parser, LiteLLM backend, no explicit max-turn or token budget (internal cap is 1,000,000 turns), temperature unset so the backend default applies, `reasoning_effort` unset, context summarization enabled with an 8000-free-token proactive threshold, and `use_responses_api=false`. No extra agent kwargs are set.

### Task set
- Which tasks: all 89 tasks in `terminal-bench@2.0`; no task-name filters.
- Tasks excluded and the reason: none. The three 8 GiB tasks (`gpt2-codegolf`, `mcmc-sampling-stan`, `rstan-to-pystan`) are retained and run in the heavy job at concurrency 1.

### Trial plan
- Trials per task per batch (k): 5 (`n_samples=5`, CLI `-k 5`).
- Number of A/A batches: 2 independent batches with identical configuration.
- Total trials: `89 tasks × 5 samples × 2 batches = 890` trials. Estimated cost: not reliably estimable before a pilot because token usage varies by task; run a 1-task × 1-sample pilot, measure per-trial cost, and set a budget cap before the full run.
- Concurrency: split plan. For each A/A batch, run one standard job for the 86 non-heavy tasks with `n_concurrent_trials=2`, then one heavy job for `gpt2-codegolf`, `mcmc-sampling-stan`, and `rstan-to-pystan` with `n_concurrent_trials=1`. Jobs within a batch run sequentially, and the two batches also run sequentially, so the peak is either two standard containers or one heavy container.
- Run order: Harbor `0.32.0` does not expose a global task-order seed/shuffle, so trial order is Harbor's deterministic dataset order within each job. Randomization is at the batch level only: the two A/A batches are separate jobs launched at different times. Record job names and start/end timestamps to check for time drift.

Job structure: `aa1-standard`, `aa1-heavy`, `aa2-standard`, `aa2-heavy`.

### Optional second configuration
- Not selected for the primary A/A study. If budget remains after the 890-trial run, add one second agent/model solely for metric-sensitivity analysis (mean pass rate vs pass@k vs pass^k); it will not be used to claim that one agent is better.

### Handling failures
- Infrastructure failure: environment build/start failures, Docker/container/exec failures, OOM-killed containers, Harbor orchestration errors, credential/API connectivity failures that prevent a valid agent or verifier outcome, and verifier infrastructure failures that prevent tests from running. Agent timeouts, nonzero agent exits, verifier assertion failures, and reward `0` are valid task outcomes, not infrastructure failures.
- Retries: `retry.max_retries=0`; no automatic retries and no replacement trials. Infrastructure-failed trials are excluded from pass/fail denominators and reported separately as an infrastructure-failure rate. A diagnostic rerun may be performed after the primary analysis, but it is not used to replace primary outcomes.
- How they are recorded: keep the original trial's exception type, exit codes, logs, timestamps, and an `infrastructure_failure` flag; do not overwrite or delete failed trials.

### Recorded for every trial
- Identifiers: job name, A/A batch (`aa1` or `aa2`), Harbor trial name/ID, task ID, sample/attempt number (1–5), Harbor version, and job config path/hash.
- Outcome: reward (`0`, `1`, or null), pass/fail, exception/error type, agent exit code, verifier exit code, infrastructure-failure flag and reason.
- Timing/resources: queued/start/finish timestamps, agent/verifier/total duration, CPU and memory limits, retry count.
- Usage/cost: prompt/completion/cached tokens and cost when exposed by Harbor or the trajectory; otherwise record null.
- Artifacts: trajectory path, verifier test-results path, container/oracle logs paths, and downloaded artifact list.

## Metrics

### Notation
- n tasks (89). Two A/A batches, b = 1 and 2. k = 5 trials per task per batch, so each task has up to m = 10 trials in total.
- x(i, b, j) is 1 if trial j of batch b on task i passed, 0 if it failed. A trial that hit an infrastructure failure has no value and is excluded from the primary analysis.

### Per-task pass rate
- p_hat(i, b) = the mean of x over the valid trials of task i in batch b.
- p_hat(i) = the mean of x over all valid trials of task i, with m_i valid trials.

### Run score and observed noise
- Run (b, j) is trial j of batch b across all tasks. Its score S(b, j) is the mean of x(i, b, j) over the tasks with a valid trial in that run. Runs with missing trials are reported with the number of tasks dropped.
- The study has 10 run scores. Observed run-to-run noise is their sample standard deviation (denominator N − 1, N = 10), reported in score points. It is also reported separately for each batch (5 runs each).

### Predicted trial noise
- Estimated pass probabilities from a few trials make p_hat(1 − p_hat) too small. Use the corrected estimate v_i = p_hat(i) (1 − p_hat(i)) * m_i / (m_i − 1).
- The predicted standard deviation of one run score from trial randomness alone is sqrt(sum over i of v_i) / n. This is compared with the observed noise.

### Components of variance
- Trial noise: the mean of v_i over tasks. This is the variability of the outcome of one trial of one task.
- Task spread: the sample variance of p_hat(i) across tasks, minus the mean of p_hat(i)(1 − p_hat(i)) / (m_i − 1). The subtraction removes the trial noise that the estimated pass rates themselves contain. This part reflects real differences in task difficulty and is not noise.
- Uncertainty of the mean score when generalizing beyond these 89 tasks: task spread / n + trial noise / (n * m).
- Infrastructure noise: the infrastructure-failure rate per batch, per task type (standard and heavy), and the difference in the mean score between the two failure-handling rules (see the Analysis plan).

### Task categories
Each task is labeled by its pooled pass rate: always passes, always fails, or sometimes passes. Only the third group contributes trial noise. The share of each group is reported.

### Metric variants
For each task with c passes out of m valid trials, and for r = 1, 3 and 5:
- pass@r = 1 − C(m − c, r) / C(m, r), the unbiased estimate of the chance that at least one of r trials passes.
- pass^r = C(c, r) / C(m, r), the unbiased estimate of the chance that all r trials pass.
- The benchmark score for each variant is the mean over tasks. The mean pass rate is the main metric.

## Analysis plan

### Data checks before any analysis
Confirm 890 trial records, no duplicates, and that every infrastructure failure has a recorded reason. Plot run score against launch time for both batches to look for drift. Any exclusions are listed with counts.

### Assumptions
Trials on the same task are independent given the task, and the configuration is stable over the study period. The A/A test and the drift plot are the checks on these assumptions.

### Primary noise estimate
- Report the observed run-to-run standard deviation with a 95% interval based on the chi-square distribution for 9 degrees of freedom, and note its relative error is about 24% because it rests on 10 runs.
- Report the predicted noise from the model, with a 95% interval from a two-stage bootstrap: resample tasks with replacement, then resample trials within each selected task, 10,000 repetitions, fixed random seed.
- Report the ratio of observed to predicted noise. A ratio clearly above 1 indicates variability beyond independent trial noise, such as drift or infrastructure effects, and is investigated.

### A/A test
- Actual split: compare batch 1 and batch 2 with the per-task difference d(i) = p_hat(i, 1) − p_hat(i, 2). The test statistic is the mean of d(i). Its interval comes from a paired bootstrap over tasks, and a p-value comes from a paired permutation test that randomly swaps the batch labels within each task.
- Random re-splits: for each task, randomly assign its 10 trials to two groups of 5, compute the same statistic, and repeat 1,000 times. The rejection rate at the 5% level should be close to 5%. A rate above about 10% means the intervals are too narrow and the method is not used for comparisons.
- Acceptance criterion: the actual split's 95% interval contains zero, and the random re-split rejection rate is near 5%. Failing either one is reported as a finding, not removed.

### Minimum detectable effect
- For two configurations with k' trials per task each, the standard error of the difference in mean pass rate is sqrt(2 * sum over i of v_i / k') / n. This assumes the two configurations have similar per-task pass rates and independent trials.
- The minimum detectable effect at 80% power and a two-sided 5% level is about 2.8 times that standard error.
- Report it for k' = 1, 3, 5 and 10, and show how it changes with the number of tasks.

### Handling infrastructure failures
- Primary analysis: failed trials are excluded and the failure rate is reported.
- Sensitivity analysis: repeat the main results counting failed trials as failures. Report both, and say whether any conclusion changes.

### Metric sensitivity (only if a second configuration is run)
Compute the mean pass rate, pass@r and pass^r for both configurations, with bootstrap intervals, and report whether their ranking changes with the metric. No claim is made about which configuration is better.

### Conclusion criteria, fixed before the data
- Noise is called practically relevant if the 95% range of a single run score exceeds [___ points]. Fill this in before the first run. One option: the typical gap between adjacent entries on the public leaderboard, read before the analysis.
- A comparison is called detectable at a given k' only if the observed difference exceeds the minimum detectable effect for that k'.

### Deviations
Any change to this plan after the first results are logged is recorded in a dated "Deviations" section with the reason. The original text is not edited.

### Reproducibility
The analysis script, the seed, the bootstrap size and the library versions are committed to the repo. Figures listed in advance: run score by batch and trial, observed against predicted noise, task pass-rate histogram, A/A difference with intervals, minimum detectable effect against k'.
