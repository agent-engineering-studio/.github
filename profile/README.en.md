<img src="https://github.com/agent-engineering-studio/.github/raw/main/assets/img/studio.svg" width="100%" alt="Agent Engineering Studio — Applied AI Research &amp; Open Source Engineering" />

[Italiano](https://github.com/agent-engineering-studio/.github/blob/main/profile/README.md) · [English](https://github.com/agent-engineering-studio/.github/blob/main/profile/README.en.md) · [Web](https://agentengineering.it/en/) · [Blog](https://agentengineering.it/en/blog/) · [Newsletter](https://www.linkedin.com/newsletters/agent-engineering-studio-7445502996655800320/)

**Agent Engineering Studio** is an independent applied research lab founded by [Giuseppe Zileni](https://github.com/gzileni). We build open-source software for querying documents, interpreting environmental data and delivering municipal services.

## Where to start

| Project | What you can do |
| --- | --- |
| [Limen](https://github.com/agent-engineering-studio/limen) | Explore 72-hour estimates of landslide, flood and wildfire hazards across Italy. |
| [Knowledge Graph](https://github.com/agent-engineering-studio/knowledge-graph) | Follow the examples from AI that Reasons to connect documents, Neo4j and agents with GraphRAG and MCP. |
| [MCP GeoServer](https://github.com/agent-engineering-studio/mcp-geo-server) | Ask for a map in plain language and see how an agent selects GeoServer layers. |
| [Spazio Comune](https://github.com/agent-engineering-studio/spazio-comune) | Find a time slot and book a municipal facility using Italian digital identity and payment services. |
| [QuandoPassa](https://github.com/agent-engineering-studio/quandopassa) | Find nearby stops and estimate bus positions from GTFS schedules without GPS tracking. |
| [AES Inference Lab](https://github.com/agent-engineering-studio/aes-inference-lab) | Compare latency and throughput across models on your own inference servers. |

> Limen provides research estimates. Consult the civil protection authorities for official warnings.

## How the projects fit together

Three example paths from data sources to applications. You can also use each data library on its own.

```mermaid
flowchart TD
 R["dpc-radar"] --> C["limen-core"]
 I["ispra-idrogeo"] --> C
 C --> L["Limen"]
 M["limen-ml"] --> L
 A["limen-agents"] --> L
 G["GeoServer"] --> S["MCP GeoServer"]
 T["GTFS"] --> Q["QuandoPassa"]
```

## Browse by area

<details>
<summary><strong>Limen architecture</strong></summary>

| Repository | Purpose |
| --- | --- |
| [limen-core](https://github.com/agent-engineering-studio/limen-core) | Cross-checks between environmental datasets |
| [limen-ml](https://github.com/agent-engineering-studio/limen-ml) | Hazard model training, calibration and evaluation |
| [limen-agents](https://github.com/agent-engineering-studio/limen-agents) | Assistants and language model integrations |
| [limen-common](https://github.com/agent-engineering-studio/limen-common) | Shared utilities for Limen libraries |

</details>

<details>
<summary><strong>Rain and rivers</strong></summary>

| Repository | Purpose |
| --- | --- |
| [dpc-radar](https://github.com/agent-engineering-studio/dpc-radar) | Observed rainfall from Italian civil protection radars |
| [regional-raingauges](https://github.com/agent-engineering-studio/regional-raingauges) | Hourly readings from regional rain gauges |
| [icon2i](https://github.com/agent-engineering-studio/icon2i) | Rainfall forecasts from ICON-2I |
| [glofas-ewds](https://github.com/agent-engineering-studio/glofas-ewds) | GloFAS river discharge and fire weather index |
| [rainfall-thresholds](https://github.com/agent-engineering-studio/rainfall-thresholds) | Rainfall thresholds for landslides |

</details>

<details>
<summary><strong>Terrain and earthquakes</strong></summary>

| Repository | Purpose |
| --- | --- |
| [ispra-idrogeo](https://github.com/agent-engineering-studio/ispra-idrogeo) | Italian landslide inventory and flood hazard maps |
| [egms-client](https://github.com/agent-engineering-studio/egms-client) | Ground motion measured by Copernicus |
| [ingv-shakemap](https://github.com/agent-engineering-studio/ingv-shakemap) | Italian earthquake data and shaking intensity maps |
| [cell-terrain](https://github.com/agent-engineering-studio/cell-terrain) | Slope, elevation and land cover per grid cell |

</details>

<details>
<summary><strong>Wildfires and satellites</strong></summary>

| Repository | Purpose |
| --- | --- |
| [fwi-chain](https://github.com/agent-engineering-studio/fwi-chain) | Canadian Fire Weather Index calculations |
| [effis-client](https://github.com/agent-engineering-studio/effis-client) | Burnt areas and fire danger indices from EFFIS |
| [firms-client](https://github.com/agent-engineering-studio/firms-client) | Active fire detections from NASA FIRMS |
| [copernicus-ems](https://github.com/agent-engineering-studio/copernicus-ems) | Satellite emergency mapping |
| [imageserver-export](https://github.com/agent-engineering-studio/imageserver-export) | GeoTIFF export from ArcGIS ImageServer |

</details>

<details>
<summary><strong>Data and development</strong></summary>

| Repository | Purpose |
| --- | --- |
| [open-decision-connectors](https://github.com/agent-engineering-studio/open-decision-connectors) | Italian and European open data through Python and MCP |
| [python-package-template](https://github.com/agent-engineering-studio/python-package-template) | Starter project for Python packages |

</details>

<details>
<summary><strong>Education and ethics</strong></summary>

| Repository | Purpose |
| --- | --- |
| [ai-fluency](https://github.com/agent-engineering-studio/ai-fluency) | Prompt engineering techniques for Claude |
| [AI-scuola](https://github.com/agent-engineering-studio/AI-scuola) | Interactive classroom activities about AI |
| [cert-forge](https://github.com/agent-engineering-studio/cert-forge) | Practice exams for Claude Certified Architect Foundations |
| [Cantiere Neemia](https://github.com/agent-engineering-studio/cantiere-neemia) | A Claude skill for exploring ethical questions in AI projects |

</details>

<details>
<summary><strong>Studio resources</strong></summary>

| Repository | Purpose |
| --- | --- |
| [Website and blog](https://github.com/agent-engineering-studio/agent-engineering-studio.github.io) | Bilingual Astro website and blog |
| [GitHub profile](https://github.com/agent-engineering-studio/.github) | Studio profile and visual assets |

</details>

## Publications

- [AI that Reasons](https://agentengineering.it/en/books/knowledge-graph/) · From knowledge graphs to agents, with Python examples.
- [Limen](https://limen-docs.agentengineering.it/) · The online book about data sources and methods, in Italian.
- [Open Data](https://agentengineering.it/en/opendata/) · Articles on public datasets, with code and limitations.

## Roadmap and contributions

Proposed priorities include comparing Limen estimates with observed events, making inference benchmarks reproducible and documenting how other municipalities can reuse the civic applications.

To contribute, open an issue in the relevant repository with a reproducible example, the data source and the expected result. Check the license in each repository.

## Founder

<img align="right" width="94" alt="Claude Certified Developer — Foundations" src="https://github.com/gzileni/gzileni/raw/main/assets/claude-certified-developer-foundations.png" />

**[Giuseppe Zileni](https://github.com/gzileni)** · AI Solution Architect, Hevolus Innovation<br>
Claude Certified Developer — Foundations · Anthropic<br>
[LinkedIn](https://www.linkedin.com/in/gzileni/) · [GitHub](https://github.com/gzileni)

<br clear="right" />
