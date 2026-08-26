# WhatsApp Business Platform — open data

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22103231.svg)](https://doi.org/10.5281/zenodo.22103231)

Dated, sourced reference data for the WhatsApp Business Platform, published under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) by
[WhaTools](https://wha.tools). This repository mirrors the datasets served live
at <https://wha.tools/api/data> and is refreshed automatically (see
[Freshness](#freshness)).

## Datasets

| File | What it is | Source page |
| --- | --- | --- |
| [`rates.json`](rates.json) / [`rates.csv`](rates.csv) | WhatsApp Business API rate card — Meta's per-message rates for 38 markets/regions in all 16 currencies Meta publishes, plus volume-tier thresholds and rates. | <https://wha.tools/whatsapp-api-pricing> |
| [`limits.json`](limits.json) / [`limits.csv`](limits.csv) | Current WhatsApp limits — group/community size, broadcast lists, message length, media and file sizes, forwarding, calls, linked devices, Business-app limits. | <https://wha.tools/whatsapp-limits> |
| [`changes.json`](changes.json) / [`changes.csv`](changes.csv) | A dated, sourced ledger of every recorded change to WhatsApp Business Platform pricing since 2019, with provenance and the figures before/after. | <https://wha.tools/whatsapp-api-pricing-history> |

The **JSON files are canonical** — each is an envelope carrying its own
`license`, `attribution`, `source`, `verified` date and `upstream` source, so a
saved copy keeps its provenance. The **CSVs are flattened convenience views**
derived from the JSON (`rates.csv` covers the per-message headline rates;
volume-tier rates live only in `rates.json`).

## Freshness

A scheduled GitHub Action ([`.github/workflows/refresh.yml`](.github/workflows/refresh.yml))
fetches the canonical JSON from <https://wha.tools/api/data> every week, rebuilds
the CSVs with [`scripts/build-csv.mjs`](scripts/build-csv.mjs), and commits only
when a figure has actually changed. Each file's own `verified` date tells you
when its numbers were last checked against the upstream source.

## Also available on

- **Hugging Face**: <https://huggingface.co/datasets/WhaTools/whatsapp-open-data>
- **Kaggle**: <https://www.kaggle.com/datasets/procomdev/whatsapp-business-platform-open-data>
- **Live JSON API** (CORS-open): <https://wha.tools/api/data>

## Citation

Cite this dataset with its DOI:

> WhaTools. *WhatsApp Business Platform Open Data*. Zenodo. https://doi.org/10.5281/zenodo.22103231

That's the concept DOI — it always resolves to the latest version; each tagged
release also gets its own version DOI. Machine-readable citation metadata is in
[`CITATION.cff`](CITATION.cff) (GitHub shows a "Cite this repository" button from
it), and the archived record on Zenodo reads [`.zenodo.json`](.zenodo.json).

## Licence & attribution

Released under **CC BY 4.0** (see [`LICENSE`](LICENSE)). The licence covers
WhaTools' compilation and presentation; the underlying facts (Meta's prices,
WhatsApp's caps) are not owned by anyone. When you use this data, credit
**WhaTools — <https://wha.tools>** and link back to the source page for the
dataset you used.
