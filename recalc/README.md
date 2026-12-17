# recalc/ — independent readings, disclosed authorship

Author of the underlying contract readings: Gabriel S.

`rr_recalc.xlsx` records Gabriel's independent readings of three source PDFs
and compares them with the rules extractor's output. The readings came before
the tool memos; the two known differences for Larkspur are recorded in issue
#62 and in `evals/recalc_known_differences.toml`.

## Authorship of the current workbook — generated with AI assistance

The current file is a **v2 generated programmatically**, created on
2 December 2026 by Gabriel with AI assistance. It is not evidence of a human
Excel session.
The three source PDFs were read first; a new workbook was then generated
programmatically with openpyxl, and the rules memos were consulted only for the
comparison column. Microsoft Excel recalculated and saved the formula caches.
The workbook was generated with openpyxl. Its Excel Author field was updated
to Gabriel S. in [PR #82](https://github.com/gabriel-fin-arch/revrec-contract-reviewer/pull/82).
The update left the worksheets, formulas and cached results unchanged.

The historical **v1**, committed as `df19e6a` on 28 October 2026, was generated
with openpyxl from Gabriel's readings. Its origin remains visible in Git
history. A genuine v2 rebuilt manually by Gabriel has **not** been committed:
this AI-generated v2 does not satisfy or replace that pending
personal evidence.

The workbook has four sheets in the required order and 38 comparison rows.
Its 58 formulas were recalculated with Excel and pass static verification:
all three footings are zero, annualized subscriptions are 144,000 GBP,
180,000 USD and 120,000 USD, and obligation weights sum to one. These are
technical checks only, not proof of authorship.

## What the check verifies

The automated check reads the `recalc` sheet and compares 38 rows across
Helix, Calderwood and Larkspur with the offline rules extractor. It requires
every difference to have a recorded issue; it does not establish who created
or edited the workbook.

From the repository root:

```bash
uv run python -m revrec_contract_reviewer.recalc_check
uv run pytest tests/test_recalc_check.py
```

The expected result is 38 compared rows, with exactly the two recorded
Larkspur differences: the termination-for-convenience field and the kind of
the 45,000 implementation obligation.
