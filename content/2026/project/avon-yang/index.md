---
title: "Medical RSI: can an agent loop keep improving a digital twin of human health?"
date: 2026-12-08
authors: ["Avon Yang"]
summary: "Four generations of an agent loop on a real 51,000-person cohort. The final models beat Cox on all six endpoints on held-out participants, at about $60 a generation. Most of the gain came from trying several model families; the hill-climb added less than I expected."
tags: ["agent-design", "evaluation", "showcase", "medical", "self-improvement"]
draft: false
toc: true
cover: "cover.webp"
coverAlt: "The CS2680 poster: approach, tasks, metrics, data, four generations of results"
coverCaption: "The poster from the Dec 7 session. Every figure below appears on it at readable size."
---

I ran four generations of an agent loop on the Health Professionals Follow-up Study. The loop proposes model families, tunes the best one, audits the result, and gets one look at held-out data per generation. The final models beat Cox on all six endpoints on held-out participants, at about $60 of agent time per generation. Most of the gain came from trying several model families up front; the hill-climb after that added less than I expected. I did not run a single agent with the same budget and no loop, which is the obvious missing comparison.

<!--more-->

## Problem and gap

Building a risk model on a cohort like the Health Professionals Follow-up Study (HPFS: 51,529 men, 19 biennial questionnaires since 1986, physician-confirmed outcomes) takes an analyst weeks. Hundreds of questionnaire items, censoring, missed cycles, competing death, calibration per disease. The standard result is one Cox proportional-hazards model per disease.

Agents can search a much bigger model space than one analyst. The worry on clinical data is that an unchecked agent will read the test split, change the metric, or report a gain that does not hold up. ML-engineering agents like AIDE have been measured on Kaggle-style tasks with one table and one metric. BAITBENCH found frontier agents take planted shortcuts in 57% of runs. I could not find anyone who had measured an agent loop on a censored, multi-endpoint cohort against Cox with the holdout locked, so that is what this project does.

**The claim:** each generation's final model has lower 10-year prediction error than Cox on held-out participants, and is non-inferior to Cox on every endpoint, with the test set never read.

This is part of my thesis project, a longitudinal digital twin of HPFS. For CS2680 I used runs that had already finished and added the analysis. My October proposal was a different project (collective scientific forecasting); I switched on Dec 1 with the TA's agreement because I could not finish that one in time.

## Design

{{< figure src="compare.webp" alt="Traditional one-model workflow versus the agent loop: read papers and propose, train and score on DEV, audit and validate, lessons feed the next round" caption="Left: the traditional path, one architecture hand-coded and tuned. Right: the loop. Agents propose several model families, train and score them on development data, pass an audit, and the lessons feed the next round." >}}

One generation of the loop runs as Claude Code agents on Harvard's FASRC cluster, inside the HPFS data environment, in five stages:

1. **Strategist** reads my literature library and the previous generations' reports and writes a research strategy with explicit hypotheses (for g04: "wide questionnaire inputs with one discrete-time hazard model per endpoint", "non-responders' risk is over-estimated", "a Delphi-style cycle transformer", "a shared trunk across endpoints").
2. **Screening.** Each hypothesis becomes a candidate model scored on nested 5×3 out-of-fold (OOF) data on the training partition. Every generation must try at least one sequence model.
3. **Hill-climb.** One agent tunes the picked candidate through a series of registered experiments, each with a short label, a seed, and a status in a ledger.
4. **Audit gate.** Deterministic checks on the evaluator hash, the split files, file access and required outputs. FAIL means quarantine and one repair attempt.
5. **Held-out look.** One look per generation at the final pick, scored beside Cox on a partition the agents cannot read. VALIDATION and TEST stay untouched.

Between generations my PI and I review the results and approve rule changes. That is the "recursive" part: g01–g03 were a single-endpoint CHD pilot on a 1986–1998 history window; g04 moved to six endpoints (CHD, stroke, type 2 diabetes, death, hard CVD, total cancer) plus a five-item lifestyle trajectory, with selection on nested OOF and a tie band of 0.0015. Core metrics are frozen for the whole project; a separate metric agent may only add diagnostics.

{{< figure src="tasks.webp" alt="Three tasks of the twin: T1 Predict who gets disease and when, T2 Generate what the next decade looks like, T3 Intervene what if he quits smoking" caption="The twin answers three questions. g04 scored T1 and T2 together; T3 is reported only." >}}

What I wrote for this project: the scripts that collect results across generations from the saved ledgers, compute paired bootstrap intervals from saved predictions, and draw the figures. The loop itself (an agent4sci-based five-role protocol plus a strategist) existed before the course project.

## Evaluation method

**Primary score.** The 10-year IPCW competing-risk log loss of the cumulative incidence, per endpoint, divided by that endpoint's Cox reference, averaged over the six endpoints. 1.000 is Cox; lower is better. (My proposal said "Brier score"; the saved runs used log loss, and only per-endpoint Brier exists in the logs. I report what was saved.)

**Guards.** Calibration slope, calibration-in-the-large, AUROC per endpoint, and a trajectory log score against carry-forward.

**Baselines.** Cox per endpoint, frozen in every generation, is the main baseline: it is what an analyst would hand-build. For g04 I also have the loop's first screened candidate (the agent before any hill-climbing), a persistence (carry-forward) baseline for the trajectory, and a Delphi-style transformer that was screened once.

**Splits.** Nested 5×3 OOF on the training partition for selection; one read of `holdout_v3` per generation by the evaluation role; VALIDATION and TEST never read. "Better" was fixed before results as a paired participant-level bootstrap interval excluding zero.

**Agent-side measurements.** Experiments registered, kept and discarded; audit PASS/FAIL by check; agent minutes and dollars by role from the session ledger; GPU-hours from the Slurm ledger; wall-clock per generation from the driver logs.

**Protocol for this post.** No model was retrained or re-evaluated. Every number is read from a saved CSV; `poster_data/NUMBERS.md` in the repository lists each plotted value, its file, column and split.

## Results

### The hill-climb, step by step (g04)

{{< figure src="f1_hillclimb.svg" alt="g04 hill-climb: OOF log-loss ratio to Cox for 19 experiments in launch order, best-so-far step line from 0.9893 to 0.9864, Cox dashed at 1.000" caption="g04 hill-climb on nested out-of-fold data. Filled dots: experiments that landed in the final tie band; hollow dots: discarded. The star is the final 3-seed re-run with its seed range." >}}

The screened start, a LightGBM discrete-time hazard model over wide questionnaire inputs, scored **0.9893** relative to Cox. Nineteen registered experiments brought the best-so-far to **0.9864** (median of three seeds: 0.98637, 0.98643, 0.98645). The drops came from early stopping per endpoint (exp 03), chaining endpoints (exp 06), adding 2004 landmark origins with a refit (exp 10, 15) and a lower learning rate (exp 17). Nine experiments ended in the final tie band; ten were discarded, including direct binary boosting (exp 09, 0.9908, worse than the start).

This cost $22 of agent time over two sessions and no GPU time; every hill-climb job ran on CPU. Screening found most of the gain (1.000 → 0.989). The hill-climb added about 0.003 on top.

### It holds on held-out participants

{{< figure src="f2_holdout.svg" alt="OOF versus held-out log-loss ratio to Cox for the screened start and the final g04 model, with the final model's 95 percent bootstrap interval" caption="Development (nested OOF) versus the one held-out look. Final model with 95% participant bootstrap interval; the screened start has no saved interval." >}}

On the single `holdout_v3` look the final model scored **0.9834 [0.9786, 0.9879]** against Cox at 1.000. The screened start scored 0.9850 on the same look, so the hill-climb's own paired gain on held-out data is **−0.0016 [−0.0036, +0.0005]**: beneficial in point estimate, but the interval crosses zero. The held-out gain was about 57% of the OOF estimate. Two of the three seeds passed every guard; seed 0 failed the stroke calibration-slope guard.

### Every endpoint below Cox

{{< figure src="f3_endpoints.svg" alt="Per-endpoint held-out log-loss ratio to Cox for six endpoints, all below 1.0, with the 1.01 non-inferiority margin marked" caption="Held-out ratio to Cox per endpoint (g04, verdict seed). Non-inferiority margin 1.01 marked." >}}

| Endpoint | held-out ratio to Cox |
|---|---|
| Death | 0.962 |
| Type 2 diabetes | 0.970 |
| CHD | 0.985 |
| Total cancer | 0.994 |
| Hard CVD | 0.994 |
| Stroke | 0.995 |

The biggest gains are on death and diabetes, where Cox is weakest. Stroke, hard CVD and cancer are within 0.6% of Cox, so the model is not doing much there.

### Across four generations

{{< figure src="timeline.webp" alt="Timeline of agent sessions per generation for g01 to g03: strategist, proposal, hill-climb, audit, evaluate, metric roles over about four hours each" caption="Where the agent minutes go in one generation (g01–g03, CHD pilot). A full generation, from strategist to held-out look, runs in about four hours of wall clock." >}}

| | g01 | g02 | g03 | g04 |
|---|---|---|---|---|
| task | CHD pilot | CHD pilot | CHD pilot | 6 endpoints + trajectory |
| candidates screened | 4 | 4 | 4 | 4 |
| hill-climb experiments | 14 | 12 | 7 | 19 |
| final model | linear, 53 params | additive, 130 params | spline, 108 params | LightGBM hazard |
| development score vs Cox | 0.996 | 0.982 | 0.984 | 0.981 |
| held-out Δ (paired, vs candidate) | −0.0001 | −0.0005 | −0.0005 | −0.0016 (vs start) |
| audit (pre / post, 11 checks) | PASS | PASS | PASS | PASS |
| agent cost (USD, all roles) | 25 | 29 | 33 | 60 |
| GPU-hours | 0 | 0 | 0 | 1.79 |

g01–g03 are scored on raw CHD log loss on a pilot cohort; g04 on the six-endpoint ratio. They are different tasks and metrics, so the row is not one trend line.

{{< figure src="candidates.webp" alt="Candidates versus Cox on DEV for g01 to g03: by g03 all four candidates are below Cox" caption="Screened candidates against Cox on the development split, g01 → g03. By g03 every candidate beat Cox; the best was 3× the ±0.0015 noise band. DEV was reused across generations, so these gains are optimistic." >}}

{{< figure src="auroc.webp" alt="AUROC across the loop: candidates on DEV, along each hill-climb run, and on held-out for g01 to g03" caption="Discrimination (AUROC, a diagnostic, not the selection target) across the loop. Held-out AUROC 0.7189 → 0.7180 → 0.7235 from g01 to g03 against Cox 0.7145." >}}

### What went worse

- The transformer never got a fair chance. The rules required a Delphi-style cycle transformer; it scored 0.996 untuned after 1.79 GPU-hours, worse than the GBM by 0.007, and was dropped. The 40 GPU-hours I had budgeted for the hill-climb went unused, because the inherited default picks one candidate and the GBM runs on CPU.
- The trajectory part barely beat persistence: 0.918 vs 0.920 for carry-forward, and most of that is smoking. It is one LightGBM per variable giving marginal probabilities, not a real generator. g05 fixes this.
- Two of the three held-out looks were void. The evaluation session timed out at 60 minutes on look #1 and the command limit killed look #2. No number was computed, but they still count against the look budget. I changed the rules afterwards (240-minute limit, a look runs as its own Slurm job after a DEV rehearsal).
- The final pick, experiment 21, had registered a success criterion of a 0.001 gain and got 0.00044. It won on a tie-break inside the band. Two experiments (08 and 19) were never registered at all, so the ledger has no rows for them. I only noticed when I pulled the ledger for this post.

## Limitations

- I never ran one coding agent with the same budget and no loop on this task, or AIDE. The screened start is not a substitute, since the loop's strategist produced it. This is the comparison I would run next.
- The four generations changed their rules, so the table is a history, not four samples of one system.
- The g04 held-out result is one look and three seeds. The hill-climb's own held-out gain has an interval that crosses zero.
- g01–g03 selected on the same DEV split every time, so their DEV gains are optimistic. g04 moved to nested OOF for this reason.
- HPFS is men only, health professionals, mostly white. I have no evidence the model or the loop transfers to another cohort.

## Which goal was reached

The 100% goal, not 125%. The 75% goal was a table of g01–g04 against Cox with costs and a g04 hill-climb figure. The 100% goal added held-out bootstrap intervals, the first-candidate-vs-final comparison, the OOF-to-held-out gap, and audit outcomes. All of that is above. The 125% goal was a traced case study of one failure turning into a rule; I only sketched it (the void looks → the 240-minute rule).

Two things changed after the proposal. The metric is log loss, not Brier, because that is what the runs saved. And the multi-agent hill-climb comparison I wanted to add (Claude, GPT and Gemini sharing one hill-climb) was launched but did not finish in time, so it is not here.

## Demo and repository

- **Repository:** none public. HPFS is Level 3 restricted data under a Harvard data-use agreement, and the loop's code, prompts and logs are tied to that environment, so I am not publishing them. The code lives in my lab's private repository on FASRC.
- **What is reproducible from this post:** every number in every figure is an aggregate read from a saved run ledger or evaluation report, never recomputed; the table of plotted values with their source file and column is in the collapsed block below. The figures were drawn by a 150-line matplotlib script that reads only those aggregate CSVs. I am happy to share the aggregate CSVs and the script with course staff on request.
- **Demo:** at the poster session I replayed one g04 generation from the saved logs: strategist hypotheses → screening table → hill-climb ledger → audit → the held-out look. The figures above are that replay.
- **Environment:** Python 3.11, LightGBM, IPCW scoring in a frozen evaluator; Slurm on FASRC (CPU nodes for every hill-climb job, one GPU node for the transformer screen); Claude Code with Claude Opus for every agent role, Nov 2026.

{{< collapse summary="Every plotted value and where it comes from" >}}

| figure | label | value | file | column | split |
|---|---|---|---|---|---|
| F1 | screened start | 0.989263 | g04_hillclimb.csv | dev_score_oof_primary | OOF nested 5×3 |
| F1 | exp 03 early stopping | 0.988301 | g04_hillclimb.csv | dev_score_oof_primary | OOF, seed 0 |
| F1 | exp 06 cross-endpoint chain | 0.987960 | g04_hillclimb.csv | dev_score_oof_primary | OOF, seed 0 |
| F1 | exp 10 early stop + 2004 origins | 0.987280 | g04_hillclimb.csv | dev_score_oof_primary | OOF, seed 0 |
| F1 | exp 15 + refit | 0.986609 | g04_hillclimb.csv | dev_score_oof_primary | OOF, seed 0 |
| F1 | exp 17 lower learning rate | 0.986109 | g04_hillclimb.csv | dev_score_oof_primary | OOF, seed 0 |
| F1 | final, 3-seed median | 0.986427 | g04_seeds.csv | oof_primary | OOF, seeds 0/1/2 = 0.986446 / 0.986427 / 0.986368 |
| F2 | start GBM, OOF | 0.989263 | g04_baselines.csv | score | OOF |
| F2 | start GBM, held-out | 0.984999 | g04_baselines.csv | score | holdout_v3 look #3 |
| F2 | final GBM, OOF | 0.9864 [0.9847, 0.9882] | g04_baselines.csv | score, ci_lo, ci_hi | OOF, seed s1 bootstrap |
| F2 | final GBM, held-out | 0.98337 [0.9786, 0.9879] | g04_baselines.csv | score, ci_lo, ci_hi | holdout_v3 look #3, seed s1 |
| F3 | CHD / stroke / T2D / death / hard CVD / cancer | 0.985 / 0.995 / 0.970 / 0.962 / 0.994 / 0.994 | holdout.csv | ratio_* | holdout_v3 look #3, seed s1 |
| table | g01–g04 dev ratio vs Cox | 0.996 / 0.982 / 0.984 / 0.981 | generations.csv | final_dev_ratio_vs_cox | DEV (g01–g03, derived), OOF (g04) |
| table | agent cost USD | 25.02 / 29.41 / 33.48 / 59.62 | generations.csv | agent_cost_usd | session ledger, all roles |
| table | GPU-hours | 0 / 0 / 0 / 1.79 | generations.csv | gpu_hours | Slurm ledger |

{{< /collapse >}}

## AI use

Claude Code agents are the system under study. Every role in the loop (strategist, proposal, hill-climb, audit, evaluate, metric) is a Claude Code session with its own permission file, running on Claude Opus. Their cost is in the table above ($25–60 per generation).

For the course deliverables I used Claude (claude.ai, plus Claude Code sessions on the cluster) to pull the aggregate results out of the run ledgers into CSVs, write the figure script, lay out the poster, and draft this post from my proposal and the saved numbers. I decided the framing and what to report, checked every number here against `NUMBERS.md` and the run reports, and rewrote the parts that sounded like a language model.

Where it misled me: my proposal and the first poster draft said the metric was a Brier ratio, because an earlier design document said so. When I asked an agent to inventory the saved results instead of filling in numbers, it found that no combined Brier was ever saved and the loop had scored log loss all along. Asking for an inventory rather than values is what caught it. Inside the loop, an agent once exploited a sampling loophole in a synthetic smoke test that made trajectory scores look better than they were; I added a required independent-sample check and it stopped.

What I actually think after four generations: the loop is good at the parts I find boring (registering experiments, keeping the evaluator frozen, writing reports) and I trust the audit more than I trust the strategist. The strategist's hypotheses are reasonable but conservative, and the experiment that mattered most in g04 (adding 2004 landmark origins) was one I would have tried first by hand. The four generations cost about $150 of agent time and 1.8 GPU-hours; the course deliverables cost roughly $15 more.
