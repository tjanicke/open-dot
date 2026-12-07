# Open DOT

Free tools for searching public transportation contract information: IDOT and Illinois Tollway
lettings, bids, consultant selections and bulletins, and Ohio DOT consultant selections. Live at
**[open-dot.org](https://open-dot.org/)**.

This repository holds the source code of the public-facing apps. Bridge structural engineering
tools are in a separate repository, [tjanicke/bridge-se](https://github.com/tjanicke/bridge-se).

| App | Live at | Folder |
|---|---|---|
| OpenBidz: IDOT bid results | [bids.open-dot.org](https://bids.open-dot.org/) | `apps/openbidz/` |
| OpenSelections: IDOT PTB consultant selections | [selections.open-dot.org](https://selections.open-dot.org/) | `apps/openselections/` |
| OpenTollz: Illinois Tollway bid results | [tolls.open-dot.org](https://tolls.open-dot.org/) | `apps/opentollz/` |
| OpenTollSelections: Tollway PSB selections | [tollselections.open-dot.org](https://tollselections.open-dot.org/) | `apps/opentollselections/` |
| ODOT Selections: Ohio DOT consultant selections | [odotselections.open-dot.org](https://odotselections.open-dot.org/) | `apps/ohioselections/` |
| Example Bridge Plans: IDOT bridge plan examples by structure type | [bridgeplans.open-dot.org](https://bridgeplans.open-dot.org/) | `apps/bridgeplans/` |
| Open Bulletins: IDOT PTB and Tollway PSB bulletin search | [bulletins.open-dot.org](https://bulletins.open-dot.org/) | `apps/open-bulletins/` |
| Open DOT Search: letting document search | [search.open-dot.org](https://search.open-dot.org/) | `apps/search/` |
| Home page | [open-dot.org](https://open-dot.org/) | `site/homepage/` |

## Where the data comes from

Every dataset behind these apps is built from publicly accessible government websites and
records: IDOT and Illinois Tollway letting results, bulletins and selection announcements, and Ohio
DOT selection records. Some values are derived from those records: OCR text of scanned documents,
search indexes, and Example Bridge Plans' automatic structure and sheet classifications.
Open DOT does not use proprietary or commercially aggregated data, and it does not publish
consultant-prepared proposals or other consultant-originated work.

## What is not in this repository

- **Data.** The bid, selection and bulletin tables (parquet and CSV files) are not included. Each
  app reads its table from a data folder or a path set by an environment variable (for example
  `OPENTOLL_DATA_FILE` or `BULLETINS_DATA`). Some Dockerfiles copy a data file into the image, so
  place the matching file next to the Dockerfile before building.
- **The data collection pipelines and server configuration**, which are kept private. For Example
  Bridge Plans that includes the index builder; only the web app (`app.py`, `sheets.py`, `web/`) is here.
- **Credentials.** Open DOT Search queries Elasticsearch and reads its credentials from
  environment variables such as `ES_USERNAME`, `ES_PASSWORD` and `ES_API_KEY` (the Open Bulletins
  command-line tool in `search_core.py` can use the same ones). None are stored here.

## Run an app locally

The Solara apps (OpenBidz, OpenSelections, OpenTollz, OpenTollSelections, ODOT Selections):

```
cd apps/openbidz
pip install -r requirements.txt
# put the data file where the app expects it, then:
solara run openbidz.py
```

Open Bulletins runs with gunicorn (`web:app`) and needs no Elasticsearch: it reads a read-only
SQLite database and the bulletin PDFs from the folder in `BULLETINS_DATA` (default `/data`):
`bulletins.sqlite3`, `pdfs/<doc_id>.pdf` for every file in the database (the app will not start if
one is missing) and, optionally, `verified-official-urls.json`.

```
cd apps/open-bulletins
pip install -r requirements.txt
BULLETINS_DATA=/path/to/data gunicorn web:app
```

Open DOT Search runs `server.py` behind a reverse proxy and needs Elasticsearch. Example Bridge
Plans runs `python3 app.py --db <finder database>` (local mode serves PDFs from `--pdf-root`).

## Keeping secrets out

This repository is public. Before each push run `bash scripts/check-secrets.sh`, or install it as
a pre-commit hook:

```
cp scripts/check-secrets.sh .git/hooks/pre-commit
```

GitHub also scans every push (`.github/workflows/secret-scan.yml`). If a secret is ever pushed,
change the secret first; removing the commit is not enough once it has been public.

## License

[GNU Affero General Public License v3.0](LICENSE) (AGPL-3.0). You may use, study, change and share
this code. If you run a modified version as a website or other network service, you must make your
modified source code available to its users under the same license. Provided without warranty.

Copyright (c) 2026 tjanicke (Open DOT)
