# 0security — Agenti AI per la sicurezza del software

> Categoria: Cybersecurity / AI agents / DevSecOps
> Stato: da valutare e testare — scheda aggiornata il 1 dicembre 2026.

## Descrizione

0security è un progetto open source di 0sec-labs per costruire ed eseguire agenti AI che individuano, verificano e aiutano a correggere vulnerabilità software. Supporta modelli configurabili, CLI, console web e integrazione GitHub Actions. Il core è distribuito con licenza MIT oppure Apache-2.0; alcune funzionalità Enterprise hanno condizioni separate.

## Funzionalità

- Analisi di repository e individuazione di vulnerabilità.
- Analisi statica tramite FoxGuard e verifica dei risultati con agenti AI.
- Proposte di correzione, report e SBOM.
- Controlli di sicurezza sulle pull request tramite GitHub Actions.
- Esecuzione locale, in container Docker o tramite installazione da sorgente.

## Link ufficiali

| Risorsa | Link |
| --- | --- |
| Repository originale | https://github.com/0sec-labs/0security |
| Sito ufficiale | https://0.security/ |
| Documentazione e installazione | https://docs.0.security/ |
| Release | https://github.com/0sec-labs/0security/releases |
| Issue e segnalazioni | https://github.com/0sec-labs/0security/issues |
| Organizzazione | https://github.com/0sec-labs |
| Docker e modalità server | https://docs.0.security/server-mode/ |
| Licenze e funzionalità Enterprise | https://docs.0.security/open-source-and-enterprise/ |
| Script di installazione | https://github.com/0sec-labs/0security/blob/main/install.sh |
| Team e ricerca | https://0.security/about/ |
| GitHub Action | https://github.com/0sec-labs/0security/blob/main/action.yml |

## Avvio rapido

Consultare la documentazione ufficiale per i requisiti del proprio sistema operativo. Prima di eseguire lo script di installazione, esaminarne il contenuto e verificare la provenienza della release. Configurare il provider AI secondo la documentazione, senza salvare chiavi API nel repository.

Dopo l'installazione, `0security` avvia la console web; `0security scan .` analizza il repository locale corrente. Per i primi test utilizzare una copia isolata di un progetto di propria proprietà.

## Possibili applicazioni ai nostri progetti

- Audit delle applicazioni web e dei template prima della pubblicazione.
- Revisione del codice prodotto con assistenti AI.
- Controlli sulle pull request in CI/CD, inizialmente non bloccanti.
- Valutazione delle dipendenze e delle correzioni suggerite prima del merge.

## Costi e precauzioni

Il core open source non richiede una licenza a pagamento; l'uso di API AI può comportare costi a consumo. Valutare budget, isolamento, permessi, trattamento del codice inviato ai provider esterni e falsi positivi. Utilizzare esclusivamente sistemi propri o esplicitamente autorizzati. Non applicare correzioni automaticamente senza revisione. Il progetto non è stato ancora installato o sottoposto a un audit indipendente per questa scheda.

## Checklist di valutazione

- [ ] Verificare requisiti e licenze della versione scelta.
- [ ] Provare in ambiente isolato su un repository di test.
- [ ] Misurare qualità dei risultati e costi del modello.
- [ ] Valutare integrazione GitHub Actions con permessi minimi.
- [ ] Decidere se adottarlo nei progetti reali.
