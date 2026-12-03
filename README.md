# Applicazioni Cloud Native: dall'architettura all'operatività

Tesi di laurea in Ingegneria e scienze informatiche, Alma Mater Studiorum – Università di Bologna, Campus di Cesena.

| | |
| --- | --- |
| **Autore** | Patrizio Bertozzi |
| **Relatore** | Prof. Mirko Viroli |
| **Correlatore** | Dott. Luigi Caiffa |
| **Anno accademico** | 2025/2026, sessione III |

📘 **[Leggi la tesi (PDF)](applicazioni-cloud-native-dall-architettura-all-operativita.pdf)** · 🎞️ [Slide della discussione (PDF)](discussione-di-laurea.pdf)

## Di cosa parla

La crescente adozione di architetture a microservizi e piattaforme cloud native ha trasformato il modo in cui le applicazioni vengono progettate, distribuite e gestite. Questa transizione porta benefici in termini di scalabilità e velocità di rilascio, ma anche una complessità operativa che richiede strumenti, pratiche e scelte architetturali consapevoli.

La tesi segue un percorso che va dai fondamenti architetturali alle sfide operative concrete. La prima parte analizza lo stato dell'arte: dal monolite ai microservizi, i pattern di comunicazione e consistenza nei sistemi distribuiti, l'orchestrazione con Kubernetes, le pratiche DevOps e GitOps, la sicurezza della supply chain, l'observability e la Site Reliability Engineering.

La seconda parte presenta un caso reale: la piattaforma IoT di SCM Group, su Google Kubernetes Engine. Il lavoro si concentra su due verticali operativi:

- **Observability**: logging strutturato, tracing distribuito, error tracking e correlazione dei segnali, con attenzione al contenimento dei costi.
- **Gestione dei secret**: dalle credenziali statiche nei repository a un modello dichiarativo con External Secrets Operator e Google Secret Manager, in cui Git descrive quale secret usa un servizio e in quale versione, e il valore arriva al servizio in base alla sua identità.

Per entrambi viene descritto il percorso completo: stato iniziale, analisi delle alternative, soluzione adottata e impatto operativo.

## Indice

**Parte I – Fondamenti delle architetture cloud native**

1. Dalle applicazioni monolitiche al cloud native
2. Architetture distribuite: microservizi e oltre
3. Container e orchestrazione
4. Automazione e pratiche DevOps
5. Observability e Site Reliability Engineering

**Parte II – Evoluzione della piattaforma IoT di SCM Group**

6. La piattaforma: contesto e architettura
7. Observability: dal refactor alla produzione
8. Gestione dei secret: da credenziali statiche a un modello dichiarativo
9. Conclusioni e sviluppi futuri

## Parole chiave

cloud native · microservizi · Kubernetes · Google Kubernetes Engine · GitOps · Infrastructure as Code · DevOps · Site Reliability Engineering · observability · OpenTelemetry · tracing distribuito · gestione dei secret · External Secrets Operator · Workload Identity

## Citare la tesi

```bibtex
@thesis{bertozzi2026cloudnative,
  author      = {Bertozzi, Patrizio},
  title       = {Applicazioni Cloud Native: dall'architettura all'operatività},
  type        = {Tesi di laurea},
  institution = {Alma Mater Studiorum -- Università di Bologna},
  location    = {Cesena},
  year        = {2026}
}
```

## Licenza

Il testo della tesi e le slide sono distribuiti con licenza [Creative Commons Attribuzione – Non commerciale – Non opere derivate 4.0 Internazionale (CC BY-NC-ND 4.0)](https://creativecommons.org/licenses/by-nc-nd/4.0/deed.it): puoi leggerli, condividerli e citarli indicando l'autore, senza usarli a fini commerciali e senza distribuirne versioni modificate. Il testo completo è nel file [LICENSE](LICENSE).

I marchi e i nomi di prodotti citati appartengono ai rispettivi proprietari.
