<img src="https://github.com/agent-engineering-studio/.github/raw/main/assets/img/studio.svg" width="100%" alt="Agent Engineering Studio — Applied AI Research &amp; Open Source Engineering" />

[Italiano](https://github.com/agent-engineering-studio/.github/blob/main/profile/README.md) · [English](https://github.com/agent-engineering-studio/.github/blob/main/profile/README.en.md) · [Web](https://agentengineering.it/) · [Blog](https://agentengineering.it/blog/) · [Newsletter](https://www.linkedin.com/newsletters/agent-engineering-studio-7445502996655800320/)

**Agent Engineering Studio** è un laboratorio indipendente di ricerca applicata fondato da [Giuseppe Zileni](https://github.com/gzileni). Sviluppiamo software open source per interrogare documenti, leggere dati ambientali e progettare servizi per i Comuni.

## Da dove iniziare

| Progetto | Cosa puoi fare |
| --- | --- |
| [Limen](https://github.com/agent-engineering-studio/limen) | Esplora su una mappa le stime di pericolo per frane, alluvioni e incendi in Italia nelle prossime 72 ore. |
| [Knowledge Graph](https://github.com/agent-engineering-studio/knowledge-graph) | Segui gli esempi di AI che Ragiona per collegare documenti, Neo4j e agenti con GraphRAG e MCP. |
| [MCP GeoServer](https://github.com/agent-engineering-studio/mcp-geo-server) | Chiedi una mappa in linguaggio naturale e scopri come un agente sceglie i livelli di GeoServer. |
| [Spazio Comune](https://github.com/agent-engineering-studio/spazio-comune) | Cerca un orario libero e prenota uno spazio comunale con SPID o CIE e pagoPA. |
| [QuandoPassa](https://github.com/agent-engineering-studio/quandopassa) | Trova la fermata più vicina e stima la posizione dei bus dagli orari GTFS, senza tracciamento GPS. |
| [AES Inference Lab](https://github.com/agent-engineering-studio/aes-inference-lab) | Confronta latenza e velocità dei modelli sui tuoi server di inferenza. |

> Le stime di Limen hanno finalità di ricerca. Per le allerte consulta la Protezione Civile.

## Come si collegano i progetti

Tre percorsi di esempio, dalle fonti agli strumenti. Le librerie di dati possono essere usate anche separatamente.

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

## Catalogo per area

<details>
<summary><strong>Architettura di Limen</strong></summary>

| Repository | Funzione |
| --- | --- |
| [limen-core](https://github.com/agent-engineering-studio/limen-core) | Incroci tra fonti ambientali |
| [limen-ml](https://github.com/agent-engineering-studio/limen-ml) | Addestramento, calibrazione e verifica dei modelli di pericolo |
| [limen-agents](https://github.com/agent-engineering-studio/limen-agents) | Assistenti e integrazioni con modelli linguistici |
| [limen-common](https://github.com/agent-engineering-studio/limen-common) | Funzioni condivise dalle librerie Limen |

</details>

<details>
<summary><strong>Pioggia e fiumi</strong></summary>

| Repository | Funzione |
| --- | --- |
| [dpc-radar](https://github.com/agent-engineering-studio/dpc-radar) | Pioggia osservata dai radar della Protezione Civile |
| [regional-raingauges](https://github.com/agent-engineering-studio/regional-raingauges) | Misure orarie dei pluviometri regionali |
| [icon2i](https://github.com/agent-engineering-studio/icon2i) | Previsioni di pioggia del modello ICON-2I |
| [glofas-ewds](https://github.com/agent-engineering-studio/glofas-ewds) | Portate fluviali GloFAS e indice di pericolo incendi |
| [rainfall-thresholds](https://github.com/agent-engineering-studio/rainfall-thresholds) | Soglie di pioggia associate alle frane |

</details>

<details>
<summary><strong>Territorio e terremoti</strong></summary>

| Repository | Funzione |
| --- | --- |
| [ispra-idrogeo](https://github.com/agent-engineering-studio/ispra-idrogeo) | Inventario delle frane e mappe di pericolosità idraulica |
| [egms-client](https://github.com/agent-engineering-studio/egms-client) | Movimenti del suolo rilevati da Copernicus |
| [ingv-shakemap](https://github.com/agent-engineering-studio/ingv-shakemap) | Terremoti e mappe di scuotimento INGV |
| [cell-terrain](https://github.com/agent-engineering-studio/cell-terrain) | Pendenza, quota e copertura del suolo per cella |

</details>

<details>
<summary><strong>Incendi e satelliti</strong></summary>

| Repository | Funzione |
| --- | --- |
| [fwi-chain](https://github.com/agent-engineering-studio/fwi-chain) | Calcolo del Canadian Fire Weather Index |
| [effis-client](https://github.com/agent-engineering-studio/effis-client) | Perimetri delle aree bruciate e indici EFFIS |
| [firms-client](https://github.com/agent-engineering-studio/firms-client) | Rilevazioni satellitari di incendi attivi da NASA FIRMS |
| [copernicus-ems](https://github.com/agent-engineering-studio/copernicus-ems) | Mappe satellitari delle emergenze |
| [imageserver-export](https://github.com/agent-engineering-studio/imageserver-export) | Esportazione GeoTIFF da ArcGIS ImageServer |

</details>

<details>
<summary><strong>Dati e sviluppo</strong></summary>

| Repository | Funzione |
| --- | --- |
| [open-decision-connectors](https://github.com/agent-engineering-studio/open-decision-connectors) | Accesso a dati aperti italiani ed europei da Python e MCP |
| [python-package-template](https://github.com/agent-engineering-studio/python-package-template) | Modello di progetto per librerie Python |

</details>

<details>
<summary><strong>Formazione ed etica</strong></summary>

| Repository | Funzione |
| --- | --- |
| [ai-fluency](https://github.com/agent-engineering-studio/ai-fluency) | Tecniche di prompting per Claude |
| [AI-scuola](https://github.com/agent-engineering-studio/AI-scuola) | Attività HTML interattive sull’IA per la classe |
| [cert-forge](https://github.com/agent-engineering-studio/cert-forge) | Simulazioni di esame per Claude Certified Architect Foundations |
| [Cantiere Neemia](https://github.com/agent-engineering-studio/cantiere-neemia) | Una skill Claude per valutare le implicazioni etiche dei progetti IA |

</details>

<details>
<summary><strong>Lo Studio</strong></summary>

| Repository | Funzione |
| --- | --- |
| [Sito e blog](https://github.com/agent-engineering-studio/agent-engineering-studio.github.io) | Codice del sito bilingue in Astro |
| [Profilo GitHub](https://github.com/agent-engineering-studio/.github) | Presentazione e materiali grafici dello Studio |

</details>

## Pubblicazioni

- [AI che Ragiona](https://agentengineering.it/books/knowledge-graph/) · Dal grafo di conoscenza agli agenti, con esempi Python.
- [Limen](https://limen-docs.agentengineering.it/) · Il libro online sulle fonti e sui metodi del progetto.
- [Open Data](https://agentengineering.it/opendata/) · Articoli sui dati pubblici, con codice e limiti di utilizzo.

## Priorità e contributi

Le priorità proposte sono confrontare le stime di Limen con gli eventi osservati, rendere ripetibili i test di inferenza e documentare il riuso dei servizi civici in altri Comuni.

Per contribuire, apri una issue nel progetto interessato con un esempio riproducibile, la fonte dei dati e il risultato atteso. Verifica la licenza del singolo repository.

## Fondatore

<img align="right" width="94" alt="Claude Certified Developer — Foundations" src="https://github.com/gzileni/gzileni/raw/main/assets/claude-certified-developer-foundations.png" />

**[Giuseppe Zileni](https://github.com/gzileni)** · AI Solution Architect, Hevolus Innovation<br>
Claude Certified Developer — Foundations · Anthropic<br>
[LinkedIn](https://www.linkedin.com/in/gzileni/) · [GitHub](https://github.com/gzileni)

<br clear="right" />
