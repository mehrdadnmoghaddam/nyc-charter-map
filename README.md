# NYC Charter Schools Map

An interactive map of every charter school site in New York City. Hover over a school to see its network, grades, enrollment and founding year. A filterable table below the map can be downloaded as CSV.

**Live map:** https://mehrdadnmoghaddam.github.io/nyc-charter-map/

There was no ready-made dataset for this, so everything was built from public New York State sources. The notebooks in this repo document each step.

---

## What the map shows

- **422 charter school sites** across the five boroughs (293 main schools and 129 satellite campuses), run by 294 charters that enrolled about 148,500 students in 2025-26.
- Pins are colored by **network**. The 8 largest networks get their own color, and smaller networks and independent schools are grey. Schools that opened in fall 2026 are drawn faded.
- **Hover card:** school name, network, grades served, enrollment, year founded, plus a note when something is worth knowing (for example, a listed address that may be an office).
- **Click a pin** for more detail: parent charter (for satellite campuses), authorizer, charter renewal date, address and district.
- **Filters:** search, borough, network, grade level, year founded, whether to include schools new in 2026, and an option to limit the table to the visible map area. The summary cards at the top update with the filters.
- **Table:** sortable by any column. Clicking a row zooms the map to that school. **Download table as CSV** exports exactly the rows currently shown.

## Data sources

| What | Source | Notes |
|---|---|---|
| Locations | NYS GIS "Charter K-12" layer (NYS ITS / NYSED) | 427 records: main schools and satellite campuses |
| Status, founding date, authorizer | NYSED "List of New York State Charter Schools" (PDF, updated Oct 2, 2025) | Open / approved but not yet open / closed |
| Satellite to parent charter | SEDREF, NYSED's institution database ("Parent INST Id" on each satellite's record) | Collected for all 133 satellites, saved in `data/reference/satellite_parents.csv` |
| Enrollment | NYSED 2025-26 Enrollment Database (BEDS Day count) | Reported per charter, not per campus |
| Grades served | SEDREF school directory report | Five NYC counties |
| Network | Website domains in the SEDREF directory, plus a few name rules | See `data/reference/networks.csv` |

## How it was built

Each notebook handles one source or step and saves its output to `data/interim/`. The last one assembles everything.

| Notebook | What it does |
|---|---|
| `00_source_inventory` | Downloads the GIS layer, profiles it and cleans it. Separates main schools from satellites, derives the borough and district from the BEDS code, and flags problems instead of deleting them. |
| `01_nysed_status` | Parses the NYSED PDF and checks the parsed counts against the PDF's own totals (352 open, 17 approved, 56 closed). |
| `02_join` | Matches GIS schools to NYSED records: BEDS code first, then institution ID. All 294 main schools matched one-to-one. |
| `03_satellites` | Links the 133 satellite campuses to their parent charters by ID. |
| `04_enrollment_grades` | Reads the Access enrollment database and adds grades served. |
| `05_networks` | Assigns networks from shared website domains, with name rules and one documented manual override. |
| `06_build_dataset` | Joins everything into `data/processed/schools.json` (read by the map) and `schools.csv`. |

The map itself is a single static page (`index.html`, using Leaflet), so GitHub Pages can host it with no server.

## Decisions and findings worth knowing

- **One pin per physical site.** Satellite campuses share their charter's enrollment, grades, founding year and authorizer, so the hover card says "whole charter, N sites" instead of presenting the number as that building's own.
- **Two borough fields.** The state's county field records where a school is chartered, not where its building is. They differ for 7 schools, so the map uses the building's location.
- **IDs instead of names.** Matching satellites to charters by name would have been right only 76 times out of 132, because networks like Success Academy name campuses after neighborhoods. The parent ID link has no such problem.
- **Errors found in the sources.** Two institution IDs in the NYSED PDF are one digit off (the GIS layer and SEDREF agree with each other), two GIS satellite records are duplicates, and the GIS layer still shows placeholder office addresses for some schools that opened in 2026.
- **Renamed schools.** "Minisink Charter School" is the charter NYSED lists as Explore Enrich, and Bronx Charter School for Excellence 6 to 9 are the former Girls Prep and Boys Prep schools.
- **Network = shared operator.** Charters that share a website domain are treated as one network. This catches affiliations names don't show (for example, STRIVE Charter School is a Success Academy school). Charters with no shared operator are labeled Independent.

## Limitations

- Enrollment is from the October 2025 count, so the 12 schools that opened in fall 2026 have no enrollment yet.
- The NYSED charter list is from October 2025. Changes after that date, such as closures in 2026, may not be reflected. Harriet Tubman Charter School is flagged because it no longer appears in the current state directory.
- Grades served are shown as a span (for example "K–8"). A school with a gap in its grades would still show the full span.
- Network assignment for Success Academy NYC 15 is a manual decision, because its website and its name point to different networks. It's the least certain value in the dataset.
- Five records are kept in the CSV but hidden from the map: an Albany placeholder address, two satellites marked inactive by the state, and the older record of two duplicated satellites. The reason for each is in the `map_status` column.

## Running it yourself

Requires Python 3.11.

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # macOS / Linux
pip install -r requirements.txt
jupyter lab
```

Run the notebooks in order, 00 to 06. The raw files are dated snapshots in `data/raw/`, so the results reproduce as long as those files are present. Two inputs are downloaded by hand:

- **NYSED enrollment database:** data.nysed.gov → Downloads → 2025-26 Enrollment Database. Save it as `data/raw/nysed_enrollment_2025-26.zip` (already included in the repo).
- **SEDREF school directory:** eservices.nysed.gov/sedreports → "IMF Institutions: Active current SY School Directory … grade-by-grade enrollment", CSV, counties Bronx, Kings, New York, Queens and Richmond. Save it as `data/raw/sedref_school_directory_<date>.csv`. It isn't committed because it contains staff contact details.

To view the map locally, run `python -m http.server` in the project folder and open http://localhost:8000. Opening `index.html` directly from disk won't work, because browsers block it from loading the data file.

## Repository structure

```
├── index.html            the map (served by GitHub Pages)
├── config.yaml           source URLs and settings
├── requirements.txt
├── notebooks/            00 to 06, one step each
└── data/
    ├── raw/              dated source snapshots
    ├── reference/        hand-checked lookup files (satellite parents, networks)
    ├── interim/          cleaned output of each notebook
    └── processed/        schools.json and schools.csv used by the map
```

## Tools

Python (pandas, requests, pdfplumber, rapidfuzz, access-parser), JupyterLab, Leaflet with Leaflet.markercluster, and an Esri Light Gray basemap. An AI assistant (Claude) was used for guidance and code review.
