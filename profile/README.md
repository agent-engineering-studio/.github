<img src="https://github.com/agent-engineering-studio/.github/raw/main/assets/img/studio.svg" width="100%" alt="Agent Engineering Studio — A personal lab for open-source experiments" />

**English** · [Italiano](https://github.com/agent-engineering-studio/.github/blob/main/profile/README.it.md) · [Website](https://agentengineering.it/en/) · [Blog](https://agentengineering.it/en/blog/) · [Open Data](https://agentengineering.it/en/opendata/) · [Newsletter](https://www.linkedin.com/newsletters/agent-engineering-studio-7445502996655800320/)

I’m [Giuseppe Zileni](https://github.com/gzileni) and **Agent Engineering Studio** is my personal lab. Here I turn public data and AI into open tools you can try, check and reuse.

## Projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://agentengineering.it/dpc-radar/"><img src="https://github.com/agent-engineering-studio/.github/raw/main/assets/img/projects/dpc-radar.jpg" width="100%" alt="dpc-radar" /></a>
<br><sub>RAINFALL</sub>
<br><strong>dpc-radar</strong>
<br>How much did it really rain at a point in Italy? Read the Civil Protection radars from Python and tell measured rain from a forecast.
<br><br><a href="https://agentengineering.it/en/blog/pioggia-radar-protezione-civile-dpc-radar/">Article</a> · <a href="https://github.com/agent-engineering-studio/dpc-radar">Code</a> · <a href="https://agentengineering.it/dpc-radar/">Website</a>
</td>
<td width="50%" valign="top">
<a href="https://agentengineering.it/ispra-idrogeo/"><img src="https://github.com/agent-engineering-studio/.github/raw/main/assets/img/projects/ispra-idrogeo.jpg" width="100%" alt="ispra-idrogeo" /></a>
<br><sub>LANDSLIDES AND FLOODS</sub>
<br><strong>ispra-idrogeo</strong>
<br>Where are the recorded landslides and the hazard areas? Explore ISPRA data and check how complete it is for each municipality.
<br><br><a href="https://agentengineering.it/en/blog/frane-pericolo-idrogeologico-ispra-idrogeo/">Article</a> · <a href="https://github.com/agent-engineering-studio/ispra-idrogeo">Code</a> · <a href="https://agentengineering.it/ispra-idrogeo/">Website</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://agentengineering.it/rainfall-thresholds/"><img src="https://github.com/agent-engineering-studio/.github/raw/main/assets/img/projects/rainfall-thresholds.jpg" width="100%" alt="rainfall-thresholds" /></a>
<br><sub>RAINFALL AND LANDSLIDES</sub>
<br><strong>rainfall-thresholds</strong>
<br>How much rain does it take for a slope to give way? Compare rainfall with past landslides and see how far to trust the threshold.
<br><br><a href="https://agentengineering.it/en/blog/soglie-pioggia-frane-rainfall-thresholds/">Article</a> · <a href="https://github.com/agent-engineering-studio/rainfall-thresholds">Code</a> · <a href="https://agentengineering.it/rainfall-thresholds/">Website</a> · <a href="https://agentengineering.it/rainfall-thresholds/explainer/">Try it in the browser</a>
</td>
<td width="50%" valign="top">
<a href="https://agentengineering.it/quandopassa/"><img src="https://github.com/agent-engineering-studio/.github/raw/main/assets/img/projects/quandopassa.jpg" width="100%" alt="QuandoPassa" /></a>
<br><sub>TRANSPORT</sub>
<br><strong>QuandoPassa</strong>
<br>Where is the bus? Its position estimated from the official timetable, the nearest stop and how to get there, with no GPS on board.
<br><br><a href="https://agentengineering.it/en/blog/bus-urbano-mappa-senza-gps-quandopassa/">Article</a> · <a href="https://github.com/agent-engineering-studio/quandopassa">Code</a> · <a href="https://agentengineering.it/quandopassa/">Website</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://agentengineering.it/spazio-comune/"><img src="https://github.com/agent-engineering-studio/.github/raw/main/assets/img/projects/spazio-comune.jpg" width="100%" alt="Spazio Comune" /></a>
<br><sub>MUNICIPAL SERVICES</sub>
<br><strong>Spazio Comune</strong>
<br>Book a municipal facility in four steps. It is a prototype: digital identity and pagoPA payments are simulated.
<br><br><a href="https://agentengineering.it/en/blog/prenotare-campo-comunale-spid-pagopa-spazio-comune/">Article</a> · <a href="https://github.com/agent-engineering-studio/spazio-comune">Code</a> · <a href="https://agentengineering.it/spazio-comune/">Website</a>
</td>
<td width="50%" valign="top">
<a href="https://agentengineering.it/en/books/knowledge-graph/"><img src="https://github.com/agent-engineering-studio/.github/raw/main/assets/img/projects/libro-en.jpg" width="100%" alt="AI that Reasons" /></a>
<br><sub>BOOK AND CODE</sub>
<br><strong>AI that Reasons</strong>
<br>From knowledge graphs to agents: the book’s Python examples, with Neo4j, GraphRAG and MCP.
<br><br><a href="https://agentengineering.it/en/books/knowledge-graph/">The book</a> · <a href="https://github.com/agent-engineering-studio/knowledge-graph">Code</a>
</td>
</tr>
</table>

## From rainfall to landslides

The first three projects answer one question together: **how much rain does it take for a slope to give way?** Each episode of the [Open Data](https://agentengineering.it/en/opendata/) series tells one part of the answer, including where the data can mislead.

```mermaid
flowchart LR
 A["dpc-radar<br>how much it rained"] --> C["rainfall-thresholds<br>how much rain it takes"]
 B["ispra-idrogeo<br>where and when it slid"] --> C
```

> [!NOTE]
> A threshold exceeded is not an alert. For official alerts, follow the [Italian Civil Protection bulletin](https://rischi.protezionecivile.gov.it/it/meteo-idro/allertamento/).

## Try it now

With nothing to install, [open the first notebook in Colab](https://colab.research.google.com/github/agent-engineering-studio/dpc-radar/blob/main/notebooks/01_first_rain_map.ipynb) and draw today’s rain map of Italy. Or install the three Python libraries:

```bash
pip install dpc-radar ispra-idrogeo rainfall-thresholds
```

## Get involved

- **Found a bug or some odd data?** Open an issue in the project and describe what you saw.
- **Want to contribute?** A fix, a test or a clearer explanation: send a pull request.
- **Work for a municipality?** QuandoPassa and Spazio Comune are designed for reuse, under the EUPL-1.2 licence.

## About me

<img align="right" width="94" alt="Claude Certified Developer — Foundations" src="https://github.com/gzileni/gzileni/raw/main/assets/claude-certified-developer-foundations.png" />

**[Giuseppe Zileni](https://github.com/gzileni)**<br>
Claude Certified Developer — Foundations · Anthropic<br>
[LinkedIn](https://www.linkedin.com/in/gzileni/) · [GitHub](https://github.com/gzileni)

<br clear="right" />

<sub>Data in the images: Italian Civil Protection Department and ISPRA IdroGEO, CC BY-SA 4.0 · maps © OpenStreetMap · borders Natural Earth and ISTAT. QuandoPassa and Spazio Comune are independent proposals, not official services of the Municipality of Gioia del Colle.</sub>
