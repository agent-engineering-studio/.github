<img src="https://github.com/agent-engineering-studio/.github/raw/main/assets/img/studio.svg" width="100%" alt="Agent Engineering Studio — A personal lab for open-source experiments" />

[Italiano](https://github.com/agent-engineering-studio/.github/blob/main/profile/README.md) · [English](https://github.com/agent-engineering-studio/.github/blob/main/profile/README.en.md) · [Web](https://agentengineering.it/) · [Blog](https://agentengineering.it/blog/) · [Newsletter](https://www.linkedin.com/newsletters/agent-engineering-studio-7445502996655800320/)

Sono [Giuseppe Zileni](https://github.com/gzileni). **Agent Engineering Studio** è il mio laboratorio personale. Qui condivido esperimenti e progetti open source su dati ambientali, servizi civici e intelligenza artificiale.

## Progetti presentati

| Codice | Cosa puoi fare | Presentazione |
| --- | --- | --- |
| [dpc-radar](https://github.com/agent-engineering-studio/dpc-radar) | Leggi le misure dei radar della Protezione Civile e scopri come distinguere la pioggia osservata da una previsione. | [Leggi il post](https://agentengineering.it/blog/pioggia-radar-protezione-civile-dpc-radar/) |
| [ispra-idrogeo](https://github.com/agent-engineering-studio/ispra-idrogeo) | Consulta l’inventario delle frane e le mappe di pericolosità idraulica di ISPRA. Scopri quanto sono completi i dati del tuo Comune. | [Leggi il post](https://agentengineering.it/blog/frane-pericolo-idrogeologico-ispra-idrogeo/) |
| [Spazio Comune](https://github.com/agent-engineering-studio/spazio-comune) | Una proposta per prenotare un impianto comunale in quattro passi, con SPID o CIE, pagoPA e un codice QR. | [Leggi il post](https://agentengineering.it/blog/prenotare-campo-comunale-spid-pagopa-spazio-comune/) |
| [QuandoPassa](https://github.com/agent-engineering-studio/quandopassa) | Trova la fermata più vicina e stima la posizione dei bus dagli orari GTFS, senza tracciamento GPS. | [Leggi il post](https://agentengineering.it/blog/bus-urbano-mappa-senza-gps-quandopassa/) |
| [Knowledge Graph](https://github.com/agent-engineering-studio/knowledge-graph) | Segui gli esempi di AI che Ragiona per collegare documenti, Neo4j e agenti con GraphRAG e MCP. | [Il libro](https://agentengineering.it/books/knowledge-graph/) |

## Dalla pioggia alle frane

Quanta pioggia è caduta prima di una frana? Il secondo articolo della rubrica [Open Data](https://agentengineering.it/opendata/) mostra come incrociare le misure radar con le frane di cui si conosce la data.

```mermaid
flowchart TD
 A["dpc-radar"] --> B["Pioggia osservata"]
 C["ispra-idrogeo"] --> D["Frane con data nota"]
 B --> E["Pioggia prima della frana"]
 D --> E
```

## Pubblicazioni

- [AI che Ragiona](https://agentengineering.it/books/knowledge-graph/) · Dal grafo di conoscenza agli agenti, con esempi Python.
- [Open Data](https://agentengineering.it/opendata/) · Articoli sui dati pubblici, con codice e limiti di utilizzo.

## Come contribuire

Vuoi collaborare? Prova un esempio e racconta in una issue cosa hai osservato. Puoi anche proporre una correzione, aggiungere un test o rendere più chiara una guida con una pull request.

## Chi sono

<img align="right" width="94" alt="Claude Certified Developer — Foundations" src="https://github.com/gzileni/gzileni/raw/main/assets/claude-certified-developer-foundations.png" />

**[Giuseppe Zileni](https://github.com/gzileni)**<br>
Claude Certified Developer — Foundations · Anthropic<br>
[LinkedIn](https://www.linkedin.com/in/gzileni/) · [GitHub](https://github.com/gzileni)

<br clear="right" />
