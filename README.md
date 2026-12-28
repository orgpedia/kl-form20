# kl-form20

Kerala's Form 20s, the final result sheets of its elections: every candidate's votes at every
polling station, each traceable to the cell of the page it was read from. Made from
[orgpedia/template.ec-form20](https://github.com/orgpedia/template.ec-form20) (its spec.md); the code is the
`ecform20` package there, and docflow and GovDoc from [orgpedia/doc](https://github.com/orgpedia/doc).

The sources and the GovDoc files are on the HuggingFace dataset
[Orgpedia/ec-form20](https://huggingface.co/datasets/Orgpedia/ec-form20), in `pdfs/kl/` and
`govdocs/kl/`, a zip an election.

    cp env.example .env      # and fill it in
    make install
    make list_all pull_hf import flow
    make help                # every target

The elections are in `state.yml`; what this state decides for itself is in `SPEC.md`.

<!-- csv:start -->
## The votes, as CSV

`csv/<election>/` has a file a constituency: a line a polling station, a column a candidate. Every line says whether the constituency's
votes agree with the Election Commission's (`check`: `pass`, `near` within 1%, `fail`, `cannot`). [csv/README.md](csv/README.md) has the columns.

| Election | Constituencies | Polling stations | Verified (pass or near) |
|---|---:|---:|---:|
| [Lok Sabha 2014](csv/ge-2014/summary.csv) | 140 | 21,127 | 21,127 |
| [Assembly by-elections 2015](csv/ab-2015/summary.csv) | 1 | 154 | 0 |
| [Assembly by-elections 2017](csv/ab-2017/summary.csv) | 1 | 166 | 0 |
| [Assembly by-elections 2018](csv/ab-2018/summary.csv) | 1 | 182 | 0 |
| [Assembly by-elections 2019](csv/ab-2019/summary.csv) | 1 | 177 | 177 |
| [Lok Sabha 2019](csv/ge-2019/summary.csv) | 140 | 25,069 | 24,185 |
| [Assembly 2021](csv/ae-2021/summary.csv) | 140 | 40,785 | 40,471 |
| [Lok Sabha 2024](csv/ge-2024/summary.csv) | 139 | 25,014 | 25,014 |
| [Assembly by-elections 2025](csv/ab-2025/summary.csv) | 1 | 263 | 263 |
| [Assembly 2026](csv/ae-2026/summary.csv) | 140 | 30,495 | 30,495 |

<!-- csv:end -->

## Status

<!-- status:start -->
| Election | Counted on | Sources | Downloaded | On the dataset | archive.org | Wayback |
|---|---|---:|---:|---:|---:|---:|
| Kerala Assembly by-elections 2015 |  | 1 | 1 | 1 | 0 | 0 |
| Kerala Assembly by-elections 2017 |  | 1 | 1 | 1 | 0 | 0 |
| Kerala Assembly by-elections 2018 |  | 1 | 1 | 1 | 0 | 0 |
| Kerala Assembly by-elections 2019 |  | 1 | 1 | 1 | 0 | 0 |
| Kerala Assembly by-elections 2025 |  | 1 | 1 | 1 | 0 | 0 |
| Kerala Assembly 2011 |  | 140 | 138 | 138 | 0 | 0 |
| Kerala Assembly 2016 |  | 140 | 0 | 0 | 0 | 0 |
| Kerala Assembly 2021 |  | 140 | 140 | 140 | 0 | 0 |
| Kerala Assembly 2026 |  | 140 | 140 | 140 | 0 | 0 |
| Lok Sabha by-elections (year not known) |  | 7 | 7 | 7 | 0 | 0 |
| Lok Sabha 2009 |  | 140 | 140 | 128 | 0 | 0 |
| Lok Sabha 2014 |  | 140 | 140 | 140 | 0 | 0 |
| Lok Sabha 2019 |  | 140 | 140 | 140 | 0 | 0 |
| Lok Sabha 2024 |  | 140 | 139 | 139 | 0 | 0 |
| **all** | | **1132** | **989** | **977** | **0** | **0** |

_Written by `make status`._
<!-- status:end -->

**Licences.** The Form 20s are the Election Commission's and the Chief Electoral Officers' publications. The text of
scanned pages is read by IndicOCR (Bodhan AI) and is under the Indic Open Model License (attribution, share-alike).
