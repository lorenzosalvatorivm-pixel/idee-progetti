# Hermes Cost Monitor — AI FinOps Manager personale

> Stato: proposta progettuale, non implementazione verificata. Obiettivo: monitorare i crediti e i costi Claude utilizzati da Hermes Agent, attribuirli alle attività e generare report mensili senza ulteriori abbonamenti software.

## 1. Obiettivi e requisiti
- Monitorare consumi Claude per richiesta, sessione, modello, progetto GitHub e categoria di attività (coding, debugging, ricerca, automazione).
- Registrare timestamp, durata, token input/output, cache read/write, costi stimati, errori, retry e identificativi delle richieste.
- Distinguere costo ufficiale del provider, credito prepagato disponibile e budget personale.
- Confrontare mesi e modelli, identificare sprechi, stimare risparmi e prevedere il consumo di fine mese.
- Generare automaticamente report PDF, Excel, CSV, Markdown e JSON.
- Supportare successivamente OpenAI Codex e altri provider, tenendo separate quote di abbonamento e spesa API.
- Funzionare in locale, senza chiamate AI aggiuntive per le normali analisi statistiche.

## 2. Architettura consigliata
Applicazione web self-hosted indipendente da Hermes, affiancata da un piccolo plugin. Evitare modifiche al core di Hermes per ridurre i problemi di aggiornamento.

```mermaid
flowchart TD
 H[Hermes Agent: hook e sessioni] --> C[Collector locale]
 A[Anthropic: Usage e Cost API] --> C
 O[OpenAI: Usage e Cost API - futuro] --> C
 C --> R[Riconciliazione]
 R --> D[(SQLite)]
 D --> W[Dashboard web]
 D --> P[Report mensili]
 D --> B[Budget Guard]
 B --> N[Notifiche Telegram o email]
 B --> H
```

Due fonti indipendenti: telemetria di Hermes per attribuzione granulare e dati Anthropic per riconciliazione contabile. Non sommare i due costi: rappresentano in parte lo stesso consumo.

## 3. Stack tecnologico
| Componente | Tecnologia |
|---|---|
| Backend e collector | Python, FastAPI |
| Database | SQLite |
| Frontend | React, Recharts |
| Distribuzione | Docker Compose oppure servizio locale |
| Report PDF | ReportLab |
| Report Excel | openpyxl |
| Scheduling | cron o timer systemd |
| Notifiche | Telegram, Discord, email, Hermes |
| Configurazione | YAML, variabili di ambiente |

Tutti i componenti software di base sono utilizzabili gratuitamente. Restano eventuali costi infrastrutturali, elettricità e analisi AI opzionali.

## 4. Integrazione Claude / Anthropic
Usare una chiave API dedicata a Hermes, preferibilmente un workspace dedicato, e una chiave amministrativa separata per il collector. Non consegnare la chiave amministrativa all'agente.

Valutare le API ufficiali Usage and Cost Report e gli endpoint Analytics citati durante la progettazione:
- `/v1/organizations/usage_report/messages`
- `/v1/organizations/cost_report`
- `/v1/organizations/analytics/usage` e `/v1/organizations/analytics/cost` (verificare disponibilità e schema nella versione corrente).

L'accesso dipende dai permessi e dall'organizzazione. Le dimensioni di raggruppamento (modello, workspace, chiave API) non sono necessariamente disponibili in tutti gli endpoint. Gestire paginazione, rate limit, bucket temporali, ritardi di contabilizzazione e risposte parziali.

### Prototipo Python
Esempio indicativo del collector Cost Report, da verificare con credenziali reali prima del rilascio:

```python
import os
from datetime import datetime, timezone
import requests

now = datetime.now(timezone.utc)
start = now.replace(day=1, hour=0, minute=0, second=0, microsecond=0)
url = "https://api.anthropic.com/v1/organizations/cost_report"
headers = {
    "x-api-key": os.environ["ANTHROPIC_ADMIN_KEY"],
    "anthropic-version": "2023-06-01",
}
params = {
    "starting_at": start.isoformat(),
    "ending_at": now.isoformat(),
    "bucket_width": "1d",
}
while True:
    response = requests.get(url, headers=headers, params=params, timeout=30)
    response.raise_for_status()
    payload = response.json()
    for bucket in payload.get("data", []):
        print(bucket)
    if not payload.get("has_more"):
        break
    params["page"] = payload["next_page"]
```

Installare con `pip install requests`. Non è un collector completo: occorre validare schema, unità monetarie, paginazione e disponibilità del servizio. Nessuna chiave nel codice o nel repository.

Il saldo prepagato non è necessariamente accessibile mediante API pubbliche: mantenere un registro di ricariche, crediti promozionali, rettifiche e scadenze. Il saldo calcolato è una stima e va confrontato con la Console. Eventuali abbonamenti o quote Claude non sono automaticamente equivalenti a crediti API.

## 5. Plugin Hermes
Hermes dispone di funzionalità di dashboard, sessioni, plugin e comando /usage, da verificare sulla release installata. Esaminare i seguenti hook candidati e verificarne firme, disponibilità e copertura:
| Hook | Scopo |
|---|---|
| pre_api_request | Correlazione richiesta in partenza |
| post_api_request | Acquisizione usage e costo |
| api_request_error | Errori e retry |
| post_auxiliary_call | Chiamate ausiliarie |
| on_session_start | Identificazione sessione e progetto |
| on_session_end | Riepilogo sessione |
| pre_llm_call | Controllo preventivo budget |

Leggere, se disponibile, `~/.hermes/state.db` esclusivamente in modalità read-only; non alterare lo schema di Hermes. Usare un database autonomo, identificatori stabili, deduplicazione e importazioni incrementali. Non registrare prompt, risposte, segreti o codice sorgente per impostazione predefinita. Attribuire il progetto tramite configurazione, working directory o identificativo repository, prevedendo una categoria non attribuita.

## 6. Modello dati
- requests: id, provider_request_id, session_id, project_id, provider, model, input_tokens, output_tokens, cache_read_tokens, cache_write_tokens, costo_stimato, valuta, status, retry_of, started_at, duration_ms.
- sessions: id, project_id, categoria, esito, numero attività completate.
- official_costs: provider, intervallo, workspace, modello se disponibile, importo, valuta, identificatore importazione.
- pricing: provider, modello, unità, tariffe input/output/cache, valid_from, valid_to, versione.
- budgets: periodo, provider/progetto, importo, valuta, soglie.
- credit_ledger: ricariche, bonus, scadenze, rettifiche.
- reports: periodo, versione, stato riconciliazione, percorso file.

Usare Decimal o interi in unità monetarie minime, non float per la contabilità. Conservare USD originali, tasso di cambio e data di conversione EUR; indicare IVA separatamente se pertinente. Usare UTC per gli eventi e Europe/Rome per i confini del report mensile, convertendoli esplicitamente in UTC per interrogare le API.

## 7. Dashboard
Mostrare spesa effettiva e stimata, budget mensile, residuo, credito stimato, token, costo per modello/progetto/attività, trend giornaliero e cumulativo, previsione fine mese, errori, retry e cache hit rate. Filtri per intervallo, provider, modello, repository e sessione. Evidenziare dati non riconciliati o in ritardo.

Esempio puramente dimostrativo:
| Indicatore | Valore |
|---|---:|
| Budget mensile | 50,00 EUR |
| Spesa | 32,84 EUR |
| Budget non utilizzato | 17,16 EUR |
| Token | 8,42 milioni |
| Risparmio cache stimato | 12,62 EUR |
| Claude Sonnet | 21,34 EUR |
| Claude Opus | 10,12 EUR |
| Claude Haiku | 1,38 EUR |

Distribuzione dimostrativa per progetto: sviluppo applicazioni 14,50 EUR; automazioni 8,20 EUR; ricerca/documentazione 6,14 EUR; manutenzione software 4,00 EUR.

## 8. Report automatico mensile
Generare il report a inizio mese per il mese precedente; ripetere la riconciliazione dopo eventuali ritardi del provider. Conservare report immutabili o versionati, esportabili in PDF, XLSX, CSV, Markdown, JSON.

Contenuto: riepilogo budget, consumo ufficiale, consumo attribuito, differenze, credito stimato, trend, ripartizione modelli/progetti, attività completate, costo per attività, cache, retry, anomalie, confronto con mese precedente e raccomandazioni.

Esempio con dati fittizi: 287 attività completate, costo medio 0,11 EUR, cache hit rate 68%, richieste ripetute 8%, risparmio cache 12,62 EUR, ulteriore risparmio potenziale 6,40 EUR. Non presentare risparmi ipotetici come reali.

## 9. Budget Guard
| Soglia | Azione proposta | Esempio budget 50 EUR |
|---|---|---:|
| 50% | Notifica informativa | 25 EUR |
| 75% | Avviso consumo elevato | 37,50 EUR |
| 90% | Proporre modello economico o routing autorizzato | 45 EUR |
| 100% | Bloccare preventivamente nuove richieste a pagamento | 50 EUR |

Prevedere avvisi per giorno, sessione e progetto; riservare costo massimo stimato delle richieste in corso, gestire concorrenza e prevedere override esplicito. Il blocco è applicabile solo alle chiamate intercettate e non garantisce assenza di sforamenti per richieste in corso, retry o dati ritardati. Usare anche i limiti del provider ove disponibili. Alert tramite Telegram, Discord, email o chat Hermes. Previsione con media giornaliera e trend, indicando incertezza.

## 10. Ottimizzazione e indicatori FinOps
- Smart Model Routing: scegliere il modello meno costoso adeguato alla qualità richiesta; valutare Haiku per classificazioni semplici, Sonnet per attività standard, Opus per problemi complessi. Non assumere equivalenza qualitativa.
- Cache Analytics: calcolare il controfattuale senza cache, sottraendo costi lettura e scrittura cache; evitare doppio conteggio dei token.
- Retry Detection: correlare tentativi falliti e richieste ripetute, distinguendo errori non fatturati.
- Cost Forecasting: stima fine mese con intervalli e ipotesi dichiarate.
- Project Tracking: costi per repository, categoria, sessione e attività completata.
- Cost Reconciliation: confronto costi locali e ufficiali per stesso periodo, valuta e perimetro.
- ROI Tracking: costo per risultato utile, senza inventare valore economico o successo delle attività.
- Historical Analysis: variazioni mese su mese, normalizzate per volume e mix di modelli.
- Multi-provider: Claude, OpenAI/Codex API e altri. Per OAuth/abbonamenti, monitorare quota se disponibile, separandola dai costi a consumo.

Calcolare il costo stimato applicando la tariffa vigente per modello e categoria token, incluse cache e strumenti fatturabili. Conservare le versioni tariffarie. Utilizzare algoritmi deterministici per non consumare crediti con il monitor stesso.

## 11. Struttura repository proposta
```text
hermes-cost-monitor/
├── README.md
├── docker-compose.yml
├── .env.example
├── config/
│   ├── budget.yaml
│   └── pricing.yaml
├── backend/
│   ├── main.py
│   ├── database.py
│   ├── collectors/
│   │   ├── anthropic.py
│   │   ├── openai.py
│   │   └── hermes.py
│   ├── analytics/
│   │   ├── costs.py
│   │   ├── optimization.py
│   │   └── forecasting.py
│   └── reports/
│       ├── pdf_report.py
│       └── excel_report.py
├── hermes-plugin/
│   ├── plugin.yaml
│   └── __init__.py
├── frontend/
├── data/
├── tests/
└── reports/
```

API backend indicative: GET /usage, /costs, /projects, /budgets, /forecast, /reports; POST /sync, /budgets, /credits, /reports. Autenticazione, validazione e accesso locale o tramite VPN.

## 12. Plugin esistenti da studiare
Candidati citati nella discussione, da verificare nel marketplace corrente prima di adottarli:
- [Token Lens](https://hermes-agent.nousresearch.com/marketplace/token-lens): analisi token per richiesta; valutare disabilitazione delle analisi AI opzionali.
- [Session Dashboard](https://hermes-agent.nousresearch.com/marketplace/session-dashboard): sessioni, costi, errori.
- [Plan Usage](https://hermes-agent.nousresearch.com/marketplace/plan-usage): quote dei piani supportati.
- [Hermes Activity](https://hermes-agent.nousresearch.com/marketplace/hermes-activity): attività dei provider.

## 13. Sicurezza e affidabilità
Chiavi amministrative in secret store o ambiente del solo collector; separare permessi, ruotare chiavi, non stampare credenziali nei log. Dashboard autenticata, HTTPS/VPN per accesso remoto, backup SQLite, migrazioni e retention configurabili. Escludere .env, database, report privati e log da Git. Nessun dato reale nel repository pubblico. Testare deduplicazione, retry, cambio tariffa, conversione valuta, concorrenza, errori API, cambio mese e fuso orario.

## 14. Roadmap
- [ ] v0.1 Cost Tracker: verificare API Anthropic, collector, SQLite, import ricariche, report base.
- [ ] v0.2 Hermes Integration: hook, sessioni, progetti, deduplicazione, riconciliazione.
- [ ] v0.3 Dashboard: grafici, filtri, budget, storico, previsioni.
- [ ] v0.4 Reporting: scheduler, report mensili PDF/XLSX/CSV/MD/JSON.
- [ ] v0.5 Budget Guard: avvisi e controlli preventivi con test di concorrenza.
- [ ] v1.0 AI Cost Optimizer: routing, cache analytics, supporto multiprovider, Codex e confronto storico.

## 15. Costi e criteri di successo
Costo software incrementale previsto: 0 EUR/mese riutilizzando il server Hermes; esclusi hardware, VPS, elettricità, servizi opzionali e consumi AI. Un MVP può partire con budget manuale da 50 EUR (esempio modificabile), collector giornaliero e report mensile. Criteri: importazioni idempotenti, totale riconciliato con Anthropic salvo differenze documentate, costi attribuiti senza doppio conteggio, report riproducibili, alert verificati e nessuna chiamata AI del monitor per impostazione predefinita.

## 16. Riferimenti
- [Hermes Agent GitHub](https://github.com/NousResearch/hermes-agent)
- [Documentazione Hermes](https://hermes-agent.nousresearch.com/docs/)
- [Anthropic documentazione API](https://platform.claude.com/docs/)
- [Anthropic Console](https://console.anthropic.com/)
- [Claude pricing](https://claude.com/pricing)
- [OpenAI API pricing](https://developers.openai.com/api/docs/pricing)

Nota: i dati della dashboard sono dimostrativi. Gli esempi API, i nomi degli hook e i plugin candidati non sono stati testati con la versione installata di Hermes o un account reale. La prima attività di implementazione deve verificarli. Non è stato creato alcun servizio attivo, né configurato un monitoraggio reale.
