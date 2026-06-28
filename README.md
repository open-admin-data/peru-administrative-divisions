# Peru Administrative Divisions / Perú



## Overview

| Item | Details |
|------|---------|
| Department | 25 |
| Province | 196 |
| District | 1,873 |
| Coordinates | ✅ Included (all levels) |
| Formats | JSON, NDJSON, CSV |
| License | CC-BY-4.0 |
| Last Updated | 2026-06-28 |
| Website | [openadmindata.org/pe](https://openadmindata.org/pe/) |
| API | [openadmindata.org/api/pe](https://openadmindata.org/api/pe/) |

## Browse by Department

| # | Department | Provinces | Districts | Link |
|---|----|----|----|------|
| 1 | Amazonas | 7 | 84 | [Browse](divisions/amazonas-pe01/) |
| 2 | Ancash | 20 | 166 | [Browse](divisions/ancash-pe02/) |
| 3 | Apurimac | 7 | 84 | [Browse](divisions/apurimac-pe03/) |
| 4 | Arequipa | 8 | 109 | [Browse](divisions/arequipa-pe04/) |
| 5 | Ayacucho | 11 | 119 | [Browse](divisions/ayacucho-pe05/) |
| 6 | Cajamarca | 13 | 127 | [Browse](divisions/cajamarca-pe06/) |
| 7 | Callao | 1 | 7 | [Browse](divisions/callao-pe07/) |
| 8 | Cusco | 13 | 112 | [Browse](divisions/cusco-pe08/) |
| 9 | Huancavelica | 7 | 100 | [Browse](divisions/huancavelica-pe09/) |
| 10 | Huanuco | 11 | 84 | [Browse](divisions/huanuco-pe10/) |
| 11 | Ica | 5 | 43 | [Browse](divisions/ica-pe11/) |
| 12 | Junin | 9 | 123 | [Browse](divisions/junin-pe12/) |
| 13 | La Libertad | 12 | 83 | [Browse](divisions/la-libertad-pe13/) |
| 14 | Lambayeque | 3 | 38 | [Browse](divisions/lambayeque-pe14/) |
| 15 | Lima | 10 | 171 | [Browse](divisions/lima-pe15/) |
| 16 | Loreto | 8 | 53 | [Browse](divisions/loreto-pe16/) |
| 17 | Madre de Dios | 3 | 11 | [Browse](divisions/madre-de-dios-pe17/) |
| 18 | Moquegua | 3 | 20 | [Browse](divisions/moquegua-pe18/) |
| 19 | Pasco | 3 | 29 | [Browse](divisions/pasco-pe19/) |
| 20 | Piura | 8 | 65 | [Browse](divisions/piura-pe20/) |
| 21 | Puno | 13 | 110 | [Browse](divisions/puno-pe21/) |
| 22 | San Martin | 10 | 77 | [Browse](divisions/san-martin-pe22/) |
| 23 | Tacna | 4 | 28 | [Browse](divisions/tacna-pe23/) |
| 24 | Tumbes | 3 | 13 | [Browse](divisions/tumbes-pe24/) |
| 25 | Ucayali | 4 | 17 | [Browse](divisions/ucayali-pe25/) |

## Data Files

| File | Format | Description |
|------|--------|-------------|
| [all-department.json](data/all-department.json) | JSON | All 25 department records |
| [all-province.json](data/all-province.json) | JSON | All 196 province records |
| [all-district.json](data/all-district.json) | JSON | All 1,873 district records |
| [all-flat.json](data/all-flat.json) | JSON | Levels 1-2 flat array |
| [all-flat.ndjson](data/all-flat.ndjson) | NDJSON | Streaming format |
| [all-flat.csv](data/all-flat.csv) | CSV | Spreadsheet format |
| [hierarchy.json](data/hierarchy.json) | JSON | Nested tree |
| [schema.json](data/schema.json) | JSON Schema | Data schema |

## Quick Start

### Python

```python
import json

with open("data/all-department.json", "r", encoding="utf-8") as f:
    data = json.load(f)

for r in data:
    print(f"{r['name']['local']} ({r['name']['en']}) — {r['children_count']['province']} provinces")
```

### JavaScript

```javascript
import { readFileSync } from "fs";

const data = JSON.parse(readFileSync("data/all-department.json", "utf-8"));
console.log(`Total: ${data.length} departments`);
```

## Schema

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `level` | integer | 1=department, 2=province, 3=district |
| `level_name` | object | Level label (local + English) |
| `name.local` | string | Name in local script |
| `name.en` | string | English name |
| `name.slug` | string | URL-safe slug |
| `parent` | object/null | Parent division reference |
| `ancestors` | array | Full ancestor chain |
| `children_count` | object | Count of children per level |
| `zip_codes` | array | Postal codes (where available) |
| `geo.lat` | string | Latitude (WGS84) |
| `geo.lon` | string | Longitude (WGS84) |

Full schema: [data/schema.json](data/schema.json)

## Hierarchy Browse

```
divisions/{department-slug}/
divisions/{department-slug}/{province-slug}/
```

Districts are listed inline in each province's README.

## AI Integration

- [llms.txt](docs/llms.txt) — Quick reference for AI agents
- [llms-full.txt](docs/llms-full.txt) — Summary with per-department links
- [Per-department data](docs/llms-full/) — Full data by department

## Citation

```
Peru Administrative Divisions Dataset (CC-BY-4.0)
URL: https://github.com/open-admin-data/peru-administrative-divisions
```

See [CITATION.cff](CITATION.cff) for machine-readable citation.

## License

- **Data**: [CC-BY-4.0](LICENSE)

## Related

- [Open Admin Data](https://openadmindata.org) — Browse, search and explore administrative divisions for every country
- [open-admin-data](https://github.com/open-admin-data) — GitHub organization with all country repos
- [ListBase](https://www.listbase.org) — Structured reference data for every country
