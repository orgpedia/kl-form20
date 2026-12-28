# form20/build_doc_

Each Form 20's GovDoc file, as printed (template.ec-form20 spec.md §E7): the text layer of born-digital pages (free),
and the tables of scanned pages read by IndicOCR in strips of rows (paid, by batch), then the Form's own arithmetic.

    make flow                the listed Forms; the scanned pages wait (nothing paid)
    make ocr                 how many strips wait, and their price
    make ocr PAY=1           sent to IndicOCR; waits up to 8 hours through every round
    make report sample       the arithmetic by election (review/f20_rows.md); review lists for Studio
    make export              the GovDoc files moved to export/form20/build_doc_/, links left

`src/flow.yml` is rendered by copier from states.yml; `conf/` holds a person's edits; `output/` the status records
(committed) and links to the GovDoc files; `batches.json` the model batches and their cost (committed).

<!-- issues -->
## Issues

Over 977 files (written by `docflow export`).

| Step | Issue | Severity | Files | Share | Count |
|---|---|---|--:|--:|--:|
| text | `core:text_left` | info | 2 | 0.2% | 14 |
| table_check | `core:table_total` | warning | 361 | 36.9% | 4,047 |
| table_check | `core:cell_spill` | warning | 122 | 12.5% | 1,306 |
| table_check | `core:table_column_empty` | info | 1 | 0.1% | 1 |
| table_check | `core:table_rows_missing` | warning | 1 | 0.1% | 1 |
| check | `f20:row_sum` | error | 63 | 6.4% | 3,530 |
| check | `f20:rows_checked` | info | 977 | 100.0% | 977 |
| check | `f20:no_vote_table` | error | 492 | 50.4% | 492 |
| check | `f20:column_sum` | error | 134 | 13.7% | 163 |
| check | `f20:pages_out_of_order` | info | 2 | 0.2% | 2 |
<!-- /issues -->
