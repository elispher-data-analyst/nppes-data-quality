# NPPES Data-Quality Profiling — Texas Provider Sample

Data-quality profiling of the [CMS NPPES healthcare provider registry](https://npiregistry.cms.hhs.gov/) — Python, pandas, Jupyter.

**Author:** Elispher Nyambura Itimu · [LinkedIn](https://www.linkedin.com/in/elispher-nyambura-a79104225) · [GitHub](https://github.com/elispher-data-analyst)

## The problem

The NPPES NPI Registry is the national directory every US health system, payer,
and analytics team relies on to identify providers. But the data is
**self-reported** — providers register once and often never update. Anyone using
the registry for provider matching, network adequacy, or claims validation
inherits its quality problems.

**How bad is it?** I pulled a 600-record sample of Texas providers from the
NPPES API v2.1 (three query slices: Houston/Internal Medicine, Dallas/Family
Medicine, Houston/Cardiology) and profiled it with pandas.

**Only 3.7% of records passed every quality check.**

![Issue summary](charts/01_issue_summary.png)

## Key findings

**1 — ZIP codes are stored in mixed formats (92% affected).**
The same column holds plain 5-digit ZIPs (`77380`) and unhyphenated ZIP+4 values
(`770903423`). Any join or geographic grouping on raw ZIP silently fails —
normalize to 5 digits first.

**2 — A specialty search doesn't return specialists (19% mismatch).**
NPPES matches a specialty query against *any* of a provider's up-to-15
taxonomies, so a search for "Internal Medicine" returns surgeons, hospitalists,
and family-medicine clinics whose primary taxonomy is something else entirely.

![Taxonomy mismatch](charts/02_taxonomy_mismatch.png)

**3 — A third of "Houston/Dallas" records don't practice there.**
24.5% practice in a different Texas city and 9% practice **outside Texas
entirely** (Kansas City, Morristown NJ, Nashville, Los Angeles…) because the
search also matches mailing addresses and records go stale after providers move.

**4 — Duplicate organization NPIs are real.**
13 records flagged, including one organization holding **four separate NPIs** and
a clinic registered twice as `1960 FAMILY PRACTICE PA` and
`1960 FAMILY PRACTICE, PA` — same phone number, two NPIs.

![Sample composition](charts/03_composition.png)

## What's in this repo

| Path | Contents |
|---|---|
| `notebooks/analysis.ipynb` | Full analysis — parsing, checks, charts, findings (executed, outputs included) |
| `data/nppes_tx_sample.csv` | Raw 600-record sample as returned by the API |
| `data/nppes_tx_enriched.csv` | Sample + parsed address components + boolean issue flags |
| `charts/` | The three summary charts as PNG |

## Method

1. **Extract** — three paginated queries to the NPPES API v2.1 (200 records each, the per-request cap)
2. **Parse** — split the single-string practice address into street / city / state / ZIP
3. **Profile** — six issue classes as boolean flags per record (regex format checks, cross-field consistency, duplicate detection on normalized names)
4. **Visualize** — matplotlib summary charts

## Limitations

A 600-record, 3-slice sample describes itself, not the full 8-million-record
registry. The city/taxonomy mismatches are partly *by design* of the search API —
but that is precisely the behavior a downstream data user has to correct for.
Data pulled July 2026.

## Tools

Python 3 · pandas · matplotlib · Jupyter · NPPES NPI Registry API v2.1
