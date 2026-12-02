# recalc/ — independent readings, disclosed authorship

`rr_recalc.xlsx` records Gabriel's independent readings of three source PDFs
and compares them with the rules extractor's output. The readings came before
the tool memos; the two known differences for Larkspur are recorded in issue
#62 and in `evals/recalc_known_differences.toml`.

## Authorship of the current workbook

The current file is **v1**, committed as `df19e6a` on 28 October 2026. It was
generated with openpyxl from Gabriel's readings; Gabriel did not build it
manually cell by cell in Excel. Its original commit message's reference to an
independent recalculation "in Excel" must not be read as a claim of manual
workbook construction. The file's core metadata identifies `openpyxl` as its
creator.

A v2 rebuilt manually by Gabriel in a new Excel workbook is planned, but **has
not been committed**. This README does not claim that such a session, its
timestamps or its provenance already exist.

Kimi assisted with this authorship disclosure on 2 December 2026. No change
was made to the workbook or to Gabriel's recorded readings.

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
