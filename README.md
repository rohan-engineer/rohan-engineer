# Rohan M · AI & Machine Learning

I’m a B.Tech student at Srinivas University looking for an AI/ML internship. I build Python applications and test how their predictions hold up when inputs shift, users make typos or a team has time to review only a small share of its data.

[LinkedIn](https://www.linkedin.com/in/rohanm05/) · [ML Lab experiments](https://github.com/rohan-engineer/DevVault/blob/main/ml-lab/README.md)

## SearchLab · When should search ask for clarification?

If someone types `schedule backup`, should a search tool suggest `schedule report`? I built a 48-query stress test and an interactive report to explore that decision.

On this synthetic benchmark, a minimum match score and a required lead over the second choice cut false suggestions from **12 to 2**. The tradeoff was **10 extra requests for clarification** among 36 answerable queries. The report lets you change both thresholds and inspect every decision.

[Results and interactive report instructions](https://github.com/rohan-engineer/DevVault/tree/main/ml-lab#when-should-search-ask-for-clarification) · [Python benchmark](https://github.com/rohan-engineer/DevVault/blob/main/ml-lab/search_stress.py) · [Regression tests](https://github.com/rohan-engineer/DevVault/blob/main/ml-lab/test_search_stress.py)

## ChurnIQ · Which 200 accounts should a team review?

I built a telecom churn application with TensorFlow and Flask, then tested a separate logistic regression baseline on 2,043 held-out accounts. **161 of the 200 highest-ranked customers churned.** Across 500 bootstrap samples, the approximate 95% interval for precision was 75–86% with the fitted model held fixed. Measuring how many customers a call would retain requires an outreach experiment.

[Application](https://github.com/rohan-engineer/churniq) · [Model audit](https://github.com/rohan-engineer/churniq/blob/main/MODEL_AUDIT.md) · [Decision lab](https://github.com/rohan-engineer/churniq/blob/main/decision_lab.py)

## Five experiments in ML Lab

| Experiment | What I found |
| --- | --- |
| [InkShift](https://github.com/rohan-engineer/DevVault/blob/main/ml-lab/inkshift.py) · Computer vision | Training on shifted digits raised accuracy on right-shifted images from 40.89% to 91.33%. Centered accuracy fell 3.11 percentage points. |
| [SearchLab](https://github.com/rohan-engineer/DevVault/blob/main/ml-lab/search_lab.py) · Retrieval | Character trigrams ranked the intended command first for all eight hand-written typos in a small catalog. Whole-word matching missed all eight. |
| [PulseWatch](https://github.com/rohan-engineer/DevVault/blob/main/ml-lab/pulsewatch.py) · Anomaly detection | An hourly baseline caught 18 of 20 simulated traffic spikes, up from 5. False alerts rose from 3 to 8. |
| [Dispatch](https://github.com/rohan-engineer/DevVault/blob/main/ml-lab/dispatch.py) · Adaptive decisions | Across 30 simulations with an abrupt change in rewards, discounting older observations reduced mean regret by about 30% versus standard Thompson sampling. |
| [QueueLab](https://github.com/rohan-engineer/DevVault/blob/main/ml-lab/queue_lab.py) · Scheduling | Across 500 simulated jobs, prioritizing shorter jobs cut mean wait from 56.2 to 22 time units. The longest wait rose from 115 to 1,637. |

## Backend and data quality

- **[DevVault](https://github.com/rohan-engineer/DevVault)** pairs a Flask API with MongoDB. Its [issue router](https://github.com/rohan-engineer/DevVault/blob/main/issue_router.py) sends ambiguous requests to human review.
- **[Contact Management](https://github.com/rohan-engineer/Contact-management-system)** uses SQLite to flag likely duplicates within each account. [Five regression tests](https://github.com/rohan-engineer/Contact-management-system/blob/main/test_duplicate_review.py) cover account boundaries, shared numbers, short inputs, read-only access and ranking.
