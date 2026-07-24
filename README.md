# SGA Career-Path Recommender — Prompt Templates

This repository provides the **prompt templates** used to generate career-path
proposals in the study:

> E. Matsuura and G. Kumoi, "Analysis of High School Students' Decision-Making
> Behavior in a Generative-AI Career Path Recommendation System," *IEEE Access*
> (submitted).

It is the companion repository referenced in the paper's Reproducibility
Statement. It is intentionally limited to the generation prompts (see
*Scope* below).

## System overview

- **Model:** OpenAI `gpt-4o-2024-11-20`
- **Temperature:** `0`
- **Per request:** three distinct career patterns (18→30 years old), returned as JSON
- **Diversity boost:** from the 6th request onward (`numRequests >= 6`) the system
  switches to a prompt that additionally asks for *novel and multi-faceted*
  paths, to counteract the low-variance tendency of LLM-generated proposals.
- **Duplicate avoidance:** already-proposed pattern names are passed back to the
  model (the `${alreadyUsedText}` block) so that later requests avoid repeating them.

## Contents

| File | Description |
|------|-------------|
| [`prompts/normal.md`](prompts/normal.md) | Prompt used for trials 1–5 |
| [`prompts/diversity_boost.md`](prompts/diversity_boost.md) | Prompt used for trials 6+ (diversity boost) |

The prompts are reproduced **verbatim in Japanese**, exactly as used in the
field experiment. Each user's free-text questionnaire responses are interpolated
into the `${...}` placeholders at request time.

### Placeholder legend

| Placeholder | Free-text questionnaire item |
|-------------|------------------------------|
| `${esMemoryAndImpact}` | Most memorable experience in elementary school |
| `${jhsMemoryAndImpact}` | Most memorable experience in junior high school |
| `${coreBeliefs}` | Values the student wants to cherish |
| `${personalStrengths}` | The student's strengths |
| `${improvementGoals}` | Aspects the student wants to grow |
| `${skillsAndHobbies}` | Special skills and hobbies |
| `${futureLifestyle}` | Desired future lifestyle / goals |
| `${postGraduationPath}` | Intended path after graduation |
| `${oneYearLater}` / `${oneYearPlan}` | One-year-ahead ideal self / action plan |
| `${age30Vision}` / `${age30Plan}` | Ideal self / action plan at age 30 |
| `${skillsToAcquire}` | Skills or abilities to acquire |
| `${decisionCriteria}` | Criteria for major life decisions |
| `${alreadyUsedText}` | Auto-generated block listing already-proposed pattern names (empty on the first request) |

## Scope — what is and is not included

**Included:** the two generation prompt templates and their settings.

**Not included, and why:**

- **The system source code.** The recommender is a running web application with
  an authentication layer and a database; its full source is not released.
- **The raw data.** The behavioral logs and free-text questionnaire responses
  are anonymized educational-assessment data from minors, used solely for
  research purposes, and are not published to protect participant privacy.

Aggregate results (cluster sizes, mean Accept rates, effect sizes, etc.) are
reported in the paper.

## License

This repository is licensed under the
[Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
See [`LICENSE`](LICENSE) for details. When reusing the material, please cite the
paper above.
