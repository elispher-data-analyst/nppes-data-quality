# NPPES Data-Quality Profiling — Texas Provider Sample

Data-quality profiling of the [CMS NPPES healthcare provider registry](https://npiregistry.cms.hhs.gov/) — Python, pandas, Jupyter.

**Author:** Elispher Nyambura Itimu · [LinkedIn](https://www.linkedin.com/in/elispher-nyambura-a79104225) · [GitHub](https://github.com/elispher-data-analyst)

## The problem

The NPPES NPI Registry is the national directory US health systems, payers, and
analytics teams rely on to identify providers. But the data is **self-reported** —
providers register once and often never update. Anyone using the registry for
provider matching, network adequacy, or claims validation inherits its quality
problems.

To measure those problems, I pulled a 600-record sample of Texas providers from the
NPPES API v2.1 (three query slices: Houston/Internal Medicine, Dallas/Family
Medicine, Houston/Cardiology) and profiled it with pandas.

## Headline findings

Three issues stood out because they affect whether a record is *usable*, not just
how it is formatted:

- **A specialty search doesn't return only specialists — 19% mismatch.**
- **A third of location-filtered records don't practise where the filter says** —
  24.5% in a different Texas city, and 9% outside Texas entirely.
- **Duplicate organisation NPIs are real** — 13 records flagged, including one
  organisation holding four separate NPIs.

A fourth, separate observation is about *formatting* rather than accuracy: ZIP codes
are stored in mixed 5-digit and ZIP+4 forms across the sample. That is expected
NPPES behaviour, not an error — but it is the first thing you have to normalise
before any join or geographic grouping will work.

![Issue summary](charts/01_issue_summary.png)

## Findings in detail

### 1 — A specialty search doesn't return only specialists (19% mismatch)

NPPES matches a specialty query against *any* of a provider's up-to-15 taxonomies,
so a search for "Internal Medicine" returns surgeons, hospitalists, and
family-medicine clinics whose **primary** taxonomy is something else. If you build a
specialty list straight from a search, roughly one in five entries is the wrong
specialty.

![Taxonomy mismatch](charts/02_taxonomy_mismatch.png)

### 2 — A third of "Houston/Dallas" records don't practise there

24.5% of records practise in a different Texas city, and 9% practise outside Texas
entirely (Kansas City, Morristown NJ, Nashville, Los Angeles…). The search also
matches mailing addresses, and records go stale after providers move — so a
state or city filter cannot be trusted without checking the practice address field.

### 3 — Duplicate organisation NPIs

13 records were flagged as duplicates or near-duplicates, including a clinic
registered twice as `1960 FAMILY PRACTICE PA` and `1960 FAMILY PRACTICE, PA` —
same phone number, two different NPIs. Punctuation-insensitive name matching is
needed to catch these.

### 4 — ZIP format is inconsistent (a normalisation step, not an error)

The ZIP column mixes plain 5-digit codes (`77380`) with unhyphenated ZIP+4 values
(`770903423`). This is valid NPPES data, but any join or geographic grouping on the
raw column silently fails. The fix is to normalise to 5 digits before use.

![Sample composition](charts/03_composition.png)

## Why this matters for a verification workflow

These findings map directly to concrete checks a provider-verification process
should run: validate against the **primary** taxonomy rather than any taxonomy,
check the practice-address state against the intended filter, normalise names and
ZIPs before deduplication, and treat stale contact details as a re-verification
signal. This mirrors the record-verification work I do as a Healthcare Data Assistant.

## What's in this repo

| Path | Contents |
| --- | --- |
| `notebooks/analysis.ipynb` | Full analysis — parsing, checks, charts, findings (executed, outputs included) |
| `data/nppes_tx_sample.csv` | Raw 600-record sample as returned by the API |
| `data/nppes_tx_enriched.csv` | Sample + parsed address components + boolean issue flags |
| `charts/` | The three summary charts as PNG |

## Method

1. **Extract** — three paginated queries to the NPPES API v2.1 (200 records each, the per-request cap)
2. **Parse** — split the single-string practice address into street / city / state / ZIP
3. **Profile** — issue classes as boolean flags per record (regex format checks, cross-field consistency, duplicate detection on normalised names)
4. **Visualise** — matplotlib summary charts

## Limitations

A 600-record, 3-slice sample describes itself, not the full 8-million-record
registry. The city and taxonomy mismatches are partly *by design* of the search
API — but that is precisely the behaviour a downstream data user has to correct
for. The ZIP formatting is standard NPPES storage, reported here as a
normalisation step rather than a data defect. Data pulled July 2026.

## Tools

Python 3 · pandas · matplotlib · Jupyter · NPPES NPI Registry API v2.1
