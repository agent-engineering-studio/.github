<img src="https://github.com/agent-engineering-studio/.github/raw/main/assets/img/studio.svg" width="100%" alt="Agent Engineering Studio — A personal lab for open-source experiments" />

**Italiano** · [English](https://github.com/agent-engineering-studio/.github/blob/main/profile/README.en.md) · [Sito](https://agentengineering.it/) · [Blog](https://agentengineering.it/blog/) · [Open Data](https://agentengineering.it/opendata/) · [Newsletter](https://www.linkedin.com/newsletters/agent-engineering-studio-7445502996655800320/)

Sono [Giuseppe Zileni](https://github.com/gzileni) e **Agent Engineering Studio** è il mio laboratorio personale. Qui trasformo dati pubblici e intelligenza artificiale in strumenti aperti che puoi provare, controllare e riusare.

## I progetti

<table>
<tr>
<td width="50%" valign="top">
<a href="https://agentengineering.it/dpc-radar/"><img src="https://github.com/agent-engineering-studio/.github/raw/main/assets/img/projects/dpc-radar.jpg" width="100%" alt="dpc-radar" /></a>
<br><sub>PIOGGIA</sub>
<br><strong>dpc-radar</strong>
<br>Quanto è piovuto davvero in un punto d’Italia? Leggi i radar della Protezione Civile da Python e distingui la pioggia misurata da una previsione.
<br><br><a href="https://agentengineering.it/blog/pioggia-radar-protezione-civile-dpc-radar/">Articolo</a> · <a href="https://github.com/agent-engineering-studio/dpc-radar">Codice</a> · <a href="https://agentengineering.it/dpc-radar/">Sito</a>
</td>
<td width="50%" valign="top">
<a href="https://agentengineering.it/ispra-idrogeo/"><img src="https://github.com/agent-engineering-studio/.github/raw/main/assets/img/projects/ispra-idrogeo.jpg" width="100%" alt="ispra-idrogeo" /></a>
<br><sub>FRANE E ALLUVIONI</sub>
<br><strong>ispra-idrogeo</strong>
<br>Dove sono le frane censite e le aree a pericolo? Consulta i dati ISPRA e scopri quanto sono completi per il tuo Comune.
<br><br><a href="https://agentengineering.it/blog/frane-pericolo-idrogeologico-ispra-idrogeo/">Articolo</a> · <a href="https://github.com/agent-engineering-studio/ispra-idrogeo">Codice</a> · <a href="https://agentengineering.it/ispra-idrogeo/">Sito</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://agentengineering.it/rainfall-thresholds/"><img src="https://github.com/agent-engineering-studio/.github/raw/main/assets/img/projects/rainfall-thresholds.jpg" width="100%" alt="rainfall-thresholds" /></a>
<br><sub>PIOGGIA E FRANE</sub>
<br><strong>rainfall-thresholds</strong>
<br>Quanta pioggia basta per far franare un versante? Confronta la pioggia con le frane del passato e scopri quanto fidarti della soglia.
<br><br><a href="https://agentengineering.it/blog/soglie-pioggia-frane-rainfall-thresholds/">Articolo</a> · <a href="https://github.com/agent-engineering-studio/rainfall-thresholds">Codice</a> · <a href="https://agentengineering.it/rainfall-thresholds/">Sito</a> · <a href="https://agentengineering.it/rainfall-thresholds/explainer/">Prova nel browser</a>
</td>
<td width="50%" valign="top">
<a href="https://agentengineering.it/quandopassa/"><img src="https://github.com/agent-engineering-studio/.github/raw/main/assets/img/projects/quandopassa.jpg" width="100%" alt="QuandoPassa" /></a>
<br><sub>TRASPORTI</sub>
<br><strong>QuandoPassa</strong>
<br>Dov’è il bus? La posizione stimata dall’orario ufficiale, la fermata più vicina e come arrivare, senza GPS a bordo.
<br><br><a href="https://agentengineering.it/blog/bus-urbano-mappa-senza-gps-quandopassa/">Articolo</a> · <a href="https://github.com/agent-engineering-studio/quandopassa">Codice</a> · <a href="https://agentengineering.it/quandopassa/">Sito</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://agentengineering.it/spazio-comune/"><img src="https://github.com/agent-engineering-studio/.github/raw/main/assets/img/projects/spazio-comune.jpg" width="100%" alt="Spazio Comune" /></a>
<br><sub>SERVIZI COMUNALI</sub>
<br><strong>Spazio Comune</strong>
<br>Prenotare un impianto comunale in quattro passi. È un prototipo: SPID, CIE e pagoPA sono simulati.
<br><br><a href="https://agentengineering.it/blog/prenotare-campo-comunale-spid-pagopa-spazio-comune/">Articolo</a> · <a href="https://github.com/agent-engineering-studio/spazio-comune">Codice</a> · <a href="https://agentengineering.it/spazio-comune/">Sito</a>
</td>
<td width="50%" valign="top">
<a href="https://agentengineering.it/books/knowledge-graph/"><img src="https://github.com/agent-engineering-studio/.github/raw/main/assets/img/projects/libro-it.jpg" width="100%" alt="AI che Ragiona" /></a>
<br><sub>LIBRO E CODICE</sub>
<br><strong>AI che Ragiona</strong>
<br>Dal grafo di conoscenza agli agenti: gli esempi in Python del libro, con Neo4j, GraphRAG e MCP.
<br><br><a href="https://agentengineering.it/books/knowledge-graph/">Il libro</a> · <a href="https://github.com/agent-engineering-studio/knowledge-graph">Codice</a>
</td>
</tr>
</table>

## Dalla pioggia alle frane

I primi tre progetti rispondono insieme a una domanda: **quanta pioggia basta per far franare un versante?** Ogni puntata della rubrica [Open Data](https://agentengineering.it/opendata/) racconta un pezzo della risposta, e dice anche dove i dati possono ingannare.

```mermaid
flowchart LR
 A["dpc-radar<br>quanto è piovuto"] --> C["rainfall-thresholds<br>quanta pioggia basta"]
 B["ispra-idrogeo<br>dove e quando è franato"] --> C
```

> [!NOTE]
> Una soglia superata non è un’allerta. Per le allerte ufficiali segui il [bollettino di criticità della Protezione Civile](https://rischi.protezionecivile.gov.it/it/meteo-idro/allertamento/).

## Prova subito

Senza installare niente, [apri il primo notebook in Colab](https://colab.research.google.com/github/agent-engineering-studio/dpc-radar/blob/main/notebooks/01_first_rain_map.ipynb) e disegna la mappa della pioggia di oggi. Oppure installa le tre librerie Python:

```bash
pip install dpc-radar ispra-idrogeo rainfall-thresholds
```

## Partecipa

- **Hai trovato un errore o un dato strano?** Apri una issue nel progetto e racconta cosa hai osservato.
- **Vuoi contribuire?** Una correzione, un test o una spiegazione più chiara: manda una pull request.
- **Lavori in un Comune?** QuandoPassa e Spazio Comune sono pensati per il riuso, con licenza EUPL-1.2.

## Chi sono

<img align="right" width="94" alt="Claude Certified Developer — Foundations" src="https://github.com/gzileni/gzileni/raw/main/assets/claude-certified-developer-foundations.png" />

**[Giuseppe Zileni](https://github.com/gzileni)**<br>
Claude Certified Developer — Foundations · Anthropic<br>
[LinkedIn](https://www.linkedin.com/in/gzileni/) · [GitHub](https://github.com/gzileni)

<br clear="right" />

<sub>Dati nelle immagini: Dipartimento della Protezione Civile e ISPRA IdroGEO, CC BY-SA 4.0 · mappe © OpenStreetMap · confini Natural Earth e ISTAT. QuandoPassa e Spazio Comune sono proposte indipendenti, non servizi ufficiali del Comune di Gioia del Colle.</sub>
