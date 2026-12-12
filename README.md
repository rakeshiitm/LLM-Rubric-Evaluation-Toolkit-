# rubric-eval

A small toolkit for the part of LLM evaluation that is easy to get wrong: the rubric itself. It does three things.

1. **Lint** a rubric for design problems before anyone grades with it.
2. **Score** model responses against a rubric, using deterministic checks where possible and a pluggable judge (offline keyword baseline or an LLM) where not.
3. **Measure reviewer agreement** (percent agreement and Cohen's kappa) when several people grade the same rubric, and list the exact decisions they disagree on.

It has no runtime dependencies. The LLM judge is an optional extra.

## Why these three

A rubric is only useful if different reviewers read it the same way. Most disagreement comes from a few repeatable causes: vague wording ("clean", "appropriate"), one criterion that hides several requirements, one criterion that dominates the score, and criteria that nobody can check mechanically. The linter flags those. The agreement command then shows where reviewers still diverge, so the rubric wording can be tightened and the check repeated.

## Install

```bash
pip install -e ".[dev]"          # tests
pip install -e ".[llm]"          # optional: LLM judge (needs ANTHROPIC_API_KEY)
```

## Rubric format

```json
{
  "id": "backend-token-bucket",
  "task": "Write a Python class RateLimiter(rate, capacity) ...",
  "pass_threshold": 0.7,
  "criteria": [
    {"id": "behaviour", "description": "...", "weight": 3,
     "check": {"type": "code_tests", "tests": "rl = RateLimiter(1.0, 2)\nassert rl.allow(0.0)"}},
    {"id": "constant_time", "description": "...", "weight": 2,
     "check": {"type": "judge", "hint_keywords": ["O(1)"]}}
  ]
}
```

| Check type | Passes when |
| --- | --- |
| `contains_any`, `contains_all`, `not_contains_any` | the listed strings are (or are not) in the response |
| `regex` | the pattern matches |
| `max_words` | the response is within `limit` words |
| `code_tests` | the first code block, followed by your assert statements, runs with exit status 0 |
| `judge` | the selected judge says so |

The score is the weighted fraction of criteria passed. A response passes when the score reaches `pass_threshold`.

## Usage

```bash
rubric-eval lint  examples/backend_token_bucket.rubric.json
rubric-eval score examples/backend_token_bucket.rubric.json examples/backend_token_bucket.responses.jsonl
rubric-eval score examples/security_sql_injection.rubric.json examples/security_sql_injection.responses.jsonl --judge llm
rubric-eval agreement examples/backend_token_bucket.ratings.json
```

Example agreement output (two reviewers, same rubric, same responses):

```
raters: reviewer_a vs reviewer_b  (10 decisions)
overall agreement: 0.80  kappa: 0.60 (substantial)
disagreements to discuss:
  resp-good / constant_time: reviewer_a=True reviewer_b=False
  resp-weak / elapsed_refill: reviewer_a=False reviewer_b=True
```

The two disagreements point at two criteria whose wording should be made more specific.

## Notes and limits

- **`KeywordJudge` is a crude offline baseline.** It passes a criterion when a hint keyword appears, so it can be fooled by a response that mentions the word without doing the thing. It refuses to guess for criteria with no `hint_keywords`. Use `--judge llm` for real semantic grading, and check the LLM judge against human ratings with the `agreement` command.
- **`code_tests` is not a security sandbox.** It runs the model's code in a separate interpreter with a timeout and nothing more. Run it inside a container or VM when grading untrusted output.
- Cohen's kappa here is for two raters and binary pass/fail decisions. For more raters use Fleiss' kappa or Krippendorff's alpha (a natural extension).
- Set `RUBRIC_EVAL_MODEL` or pass `--model` to choose the judge model.

## Tests

```bash
pytest -q
```

Covers schema validation, every check type (including timeouts), weighted scoring arithmetic, kappa against hand-computed values, the linter rules, and verdict parsing.

## Project layout

```
src/rubric_eval/
  schema.py     rubric and response models with validation
  checks.py     deterministic checks, code execution with a timeout
  judges.py     KeywordJudge, LLMJudge, verdict parsing
  scoring.py    weighted scoring
  lint.py       rubric design checks
  agreement.py  percent agreement, Cohen's kappa, disagreement listing
  cli.py        lint / score / agreement commands
examples/       two rubrics, sample responses, sample reviewer ratings
tests/
```
