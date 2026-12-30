<p align="center"><img src="assets/banner.svg" width="100%" alt="geoserver.meioambiente.mg.gov.br: 7,284 API endpoints for AI agents. agentpopulation.com."></p>

# geoserver.meioambiente.mg.gov.br API endpoints

**7,284 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 1 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/geoserver_meioambiente_mg_gov_br_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 7,284.

Selection rule: rows of one service, `geoserver.meioambiente.mg.gov.br` (https://geoserver.meioambiente.mg.gov.br); rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-25 and 2026-12-25 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/geoserver_meioambiente_mg_gov_br_API_Endpoints_AgentPopulation_part01.csv.gz` | 7,284 |
| `data/geoserver_meioambiente_mg_gov_br_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/geoserver_meioambiente_mg_gov_br_API_Services_AgentPopulation.csv` | 1 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| geoserver.meioambiente.mg.gov.br | geoserver.meioambiente.mg.gov.br | 7,284 |

## Examples

- [IDE:ide\_240303\_do4\_suacui\_grande\_compart\_bacia\_pol](https://geoserver.meioambiente.mg.gov.br/ows?service=WFS&version=2.0.0&request=GetFeature&typeNames=IDE%3Aide_240303_do4_suacui_grande_compart_bacia_pol&count=5&outputFormat=application%2Fjson) · geoserver.meioambiente.mg.gov.br · 2026-12-25
- [ZAP - Sub-bacia Ipanema - Silvicultura em APP hídrica](https://geoserver.meioambiente.mg.gov.br/ows?service=WFS&version=2.0.0&request=GetFeature&typeNames=IDE%3Aide_240209_mg_ipanema_isapp_pol&count=5&outputFormat=application%2Fjson) · geoserver.meioambiente.mg.gov.br · 2026-12-25
- [IDE:ide\_240213\_mg\_brejao\_cad\_uso\_insignif\_pto](https://geoserver.meioambiente.mg.gov.br/IDE/ows?service=WFS&version=2.0.0&request=GetFeature&typeNames=IDE%3Aide_240213_mg_brejao_cad_uso_insignif_pto&count=5&outputFormat=application%2Fjson) · geoserver.meioambiente.mg.gov.br · 2026-12-25
- [IDE:ide\_240220\_sf5\_jequitiba\_nasc\_corrigidas\_pto](https://geoserver.meioambiente.mg.gov.br/IDE/wfs?service=WFS&version=2.0.0&request=GetFeature&typeNames=IDE%3Aide_240220_sf5_jequitiba_nasc_corrigidas_pto&count=5&outputFormat=application%2Fjson) · geoserver.meioambiente.mg.gov.br · 2026-12-25
- [IDE:ide\_240202\_mg\_riomanso\_app\_puc\_pol](https://geoserver.meioambiente.mg.gov.br/IDE/wms/kml?service=WFS&version=2.0.0&request=GetFeature&typeNames=IDE%3Aide_240202_mg_riomanso_app_puc_pol&count=5&outputFormat=application%2Fjson) · geoserver.meioambiente.mg.gov.br · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: geojson 7,284.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
