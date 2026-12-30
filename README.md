<p align="center"><img src="assets/banner.svg" width="100%" alt="panoramax.openstreetmap.fr: 19,643 API endpoints for AI agents. agentpopulation.com."></p>

# panoramax.openstreetmap.fr API endpoints

**19,643 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 1 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/panoramax_openstreetmap_fr_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 19,643.

Selection rule: rows of one service, `panoramax.openstreetmap.fr` (https://panoramax.openstreetmap.fr); rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-25 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/panoramax_openstreetmap_fr_API_Endpoints_AgentPopulation_part01.csv.gz` | 19,643 |
| `data/panoramax_openstreetmap_fr_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/panoramax_openstreetmap_fr_API_Services_AgentPopulation.csv` | 1 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| panoramax.openstreetmap.fr | panoramax.openstreetmap.fr | 19,643 |

## Examples

- [2015-04-29\_St-Maur-Bercy-vélo](https://panoramax.openstreetmap.fr/api/collections/12948846-951b-47de-b619-b4e4b94f113c/items?limit=5) · panoramax.openstreetmap.fr · 2026-12-25
- [2018-05-15T14:44:05.676Z](https://panoramax.openstreetmap.fr/api/collections/cdf98bd6-4d6d-419c-88b4-8730b6e3243d/items?limit=5) · panoramax.openstreetmap.fr · 2026-12-25
- [2017-08-06T12:59:36.540Z](https://panoramax.openstreetmap.fr/api/collections/d390a54a-83d6-4a92-8bca-4ee7b771a978/items?limit=5) · panoramax.openstreetmap.fr · 2026-12-25
- [2016-05-28T16:25:49.151Z](https://panoramax.openstreetmap.fr/api/collections/194b543b-7454-411b-8f15-4ed84b47e652/items?limit=5) · panoramax.openstreetmap.fr · 2026-12-25
- [2021-05-01\_09H36mn01s\_droite](https://panoramax.openstreetmap.fr/api/collections/5d532bbf-f004-4d68-b17e-0dee34153715/items?limit=5) · panoramax.openstreetmap.fr · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 19,443, geojson 200.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
