<!-- One PR per issue. Fill in every section; "nothing" is a valid answer. -->

Closes #

## What the issue asked

<!-- The acceptance criteria, in a line or two. -->

## What was drafted

<!-- What Gabriel S. drafted with any disclosed AI assistance: code, tests,
docs and this description. Git authorship belongs to Gabriel S. alone. -->

## What I changed or rejected in review

<!-- What I decided, rewrote, sent back or turned down, and why. Filled in by me
when I review. -->

## How it was verified

- [ ] `uv run pre-commit run --all-files`: ruff and the other hooks CI runs
- [ ] `uv run mypy`: no issues
- [ ] `uv run pytest -q` with `ANTHROPIC_API_KEY` empty
- [ ] The offline review still runs (`generate-corpus`, `review --extractor
      rules`, `eval --extractor rules`), every citation resolves, and no
      tracked file changes
- [ ] No call to the Anthropic API, or the call, its cost estimate and my
      approval are noted here
- [ ] CI green on this PR, in all five jobs (`test`, `recalc`, `provenance`,
      `container` and `lowest-versions`)
- [ ] Every number or claim in the changed text checked against the output it
      comes from
