# AI Caption Writer: Evaluation Project

> **Status: in progress (December 2026).** The structure is set up and the files are filling in. Results and the findings report will be added once the evaluation runs are complete.

## What this is

A system prompt for an AI caption writer inside a social app, and a complete evaluation of how well different models follow it.

A small business describes a post, for example *"new jollof rice combo, ₦3,500, this weekend only"*, and the AI writes the caption. The task tests tone, grammar, factual accuracy, safety and social media judgment all at once.

This project shows the full loop of evaluating AI-written content:

1. **Write the rules:** a content guideline for what a good caption is.
2. **Turn them into instructions:** a system prompt for the model.
3. **Define "correct":** a golden set of 20 test cases with ideal answers.
4. **Make quality measurable:** a 12-line rubric of atomic, observable checks, with critical-failure flags.
5. **Run it:** 3 models from different providers, compared with [promptfoo](https://www.promptfoo.dev/) through OpenRouter.
6. **Check the scoring:** a rater calibration exercise to test whether the rubric gives consistent verdicts.
7. **Analyse and improve:** failure patterns, a revised v2 prompt, and a before-and-after comparison.
8. **Report:** a short findings report with charts.

## What's inside

| Folder or file | Contents |
|---|---|
| `guideline/` | Content guideline for the caption writer |
| `prompts/` | System prompt v1 and v2 |
| `golden_set/` | 20 test cases with ideal captions |
| `rubric/` | Evaluation rubric v1 and v2 |
| `eval/` | promptfoo configs used to run the models |
| `results/` | Model outputs and scores |
| `analysis/` | Link to the scoring sheet |
| `report/` | Findings report |
| `DECISION_LOG.md` | Dated notes on every design choice and why I made it |

## Progress

- [x] Project setup
- [ ] Content guideline
- [ ] System prompt v1
- [ ] Golden set
- [ ] Rubric
- [ ] Model runs (v1)
- [ ] Scoring and rater calibration
- [ ] Failure analysis and system prompt v2
- [ ] Model runs (v2) and comparison
- [ ] Findings report and walkthrough video

## About

Built by [Victoria Agbomeji](https://victoriaagbomeji.com/), who trains AI agents on what people expect from them, then scores how well they do it.

This is an original, independent project. All test cases, prompts and data were written for it, and none come from any employer or client.
