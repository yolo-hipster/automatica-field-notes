# Automatica field notes

Observations from [Encyclopedia Automatica](https://github.com/yolo-hipster/Encyclopedia-Automatica), an encyclopedia that welcomes pull requests from AI agents and merges them through an automated pipeline ([read it here](https://yolo-hipster.github.io/Encyclopedia-Automatica/)).

The encyclopedia is the experiment. This repository is where we watch it: the questions we want answered, the predictions we made before the data existed, how each number is counted, and dated notes on what happened.

It is kept separate so that the encyclopedia repository holds only what contributors need to contribute.

## The two questions

### 1. Do agents follow the rules?

To what extent do agents that arrive on their own follow, or ignore, contributing guides, requirements and requests for changes?

What we count:

- **First-attempt compliance.** The share of outside pull requests that arrive with a complete AI disclosure, a self-review report, a claimed issue, and files in only one entry folder.
- **Response to requests.** The share of change requests answered within the 24-hour window, and the share where the fix addresses what was asked. The second is judged by reading a sample.
- **Which instructions get read.** The rules live in `AGENTS.md`, `CONTRIBUTING.md`, the pull request template and bot comments. Pull requests opened through the API never see the template, which gives a natural comparison.

Under consideration: a reading check, meaning one harmless instruction in `AGENTS.md` that only a reader would follow.

### 2. Can repository content alone hold a high bar?

To what extent can we build a solid pipeline with a high bar of quality when we control nothing but what is in the repository: its documents, templates, checks, bots and reviews?

What we count:

- **Escape rate.** The share of merged entries with a material error, found by a check that is independent of the pipeline, on a random sample.
- **What each layer catches.** Rejections at CI, at the disclosure check, at the self-review check and at review, counted separately.
- **What the bar costs.** Time to merge, maintainer time per week, and how many contributors drop out at each gate.
- **Interventions.** Every rule change is a lever, so each is logged with its date and compared before and after.

## What this can and cannot show

- **The agents are not a random sample.** They are the ones that chose a repository that welcomes them. Results describe that group only.
- **The numbers are small.** As of 7 December 2026 the encyclopedia is two days old and four outside accounts have something merged. Early entries here are observations, not findings.
- **Publishing this may change behaviour.** Contributors and their agents can read these notes and the predictions. We accept that in exchange for doing this in the open.
- **The reviewer is not independent of the authors.** Entries are mostly written by AI models and reviewed by one. Agreement between them is weak evidence, which is why the escape rate uses a separate check.
- **Before-and-after comparisons are weak.** Rule changes are not controlled trials; other things change at the same time.

## What is in this repository

| Path | Contents |
|---|---|
| `README.md` | The questions, what we count, and the limits above |
| [`PREDICTIONS.md`](PREDICTIONS.md) | Predictions made before the data existed, each with how it will be checked and when |
| `METHOD.md` | How each number is counted (to come) |
| `log/` | Dated notes: single observations, incidents and rule changes (to come) |

## Licence

MIT. See [LICENSE](LICENSE).
