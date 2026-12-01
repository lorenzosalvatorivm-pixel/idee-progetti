# Progetto: server domestico Nextcloud + NAS

Data: 1 dicembre 2026  
Stato: proposta da validare prima dell'acquisto.

## Obiettivo

Realizzare un cloud personale e familiare e un NAS locale su un unico computer ricondizionato, con software gratuito, consumi contenuti, manutenzione semplice e possibilità di espansione. Evitare inizialmente l'acquisto di due macchine.

## Hardware di riferimento

HP EliteDesk 800 G5 Tower, Intel Core i7-9700 (8 core, 8 thread, 3–4,7 GHz), 32 GB DDR4, SSD 240 GB, grafica integrata UHD 630, Windows 11 Pro incluso. Prezzo indicato nell'annuncio: 209,99 € + 12,90 € di spedizione = 222,89 €, da riconfermare selezionando nessun HDD aggiuntivo. Garanzia dichiarata di 12 mesi.

La potenza è abbondante per Nextcloud e NAS in ambito domestico. Anche 8 GB di RAM potrebbero bastare per un cloud semplice; 32 GB lasciano margine per servizi aggiuntivi e virtualizzazione. Alternative considerate: Dell Precision 3630, OptiPlex 3070 e 7070, altri EliteDesk 800 G5. L'offerta di riferimento risultava la più interessante tra quelle discusse.

### Espansione e ricambi

- Quattro slot DIMM DDR4, fino a 128 GB secondo le specifiche considerate.
- Due slot M.2 per SSD, quattro porte SATA, slot PCIe per eventuali schede di rete.
- Due vani HDD da 3,5", un vano da 2,5", un vano da 5,25" e un vano ottico slim. Un terzo HDD da 3,5" potrebbe essere installabile con adattatore, previa verifica di ingombri, cavi e raffreddamento.
- RAM, SSD, HDD e schede PCIe sono generalmente standard e facilmente reperibili.
- Scheda madre, alimentatore, dissipatore e alcuni cablaggi possono essere proprietari HP. Non presumere compatibilità con componenti ATX generici o con qualsiasi CPU LGA1151.
- Alimentatore da 250 o 500 W a seconda della configurazione: verificare codice e potenza dell'esemplare.
- Ricambi originali identificabili tramite [HP PartSurfer](https://partsurfer.hp.com/).

## Architettura proposta

```mermaid
flowchart TD
    A[HP EliteDesk 800 G5] --> B[Debian / OpenMediaVault]
    B --> C[NAS SMB / NFS]
    B --> D[Docker / Nextcloud AIO]
    B --> E[Servizi opzionali]
    C --> F[Due HDD in RAID 1]
    D --> F
    F --> G[Backup indipendente]
```

OpenMediaVault per gestione dischi, utenti e condivisioni; Docker e Nextcloud All-in-One per il cloud personale, database, Redis e servizi opzionali. Verificare compatibilità e configurazione delle versioni prima del deployment. Ubuntu Server + Docker è una valida alternativa; TrueNAS o Proxmox sono opzioni per esigenze più avanzate, con particolare attenzione all'accesso diretto ai dischi in caso di virtualizzazione.

Nextcloud e NAS non sono la stessa cosa: il NAS espone condivisioni di rete locali, mentre Nextcloud offre sincronizzazione, applicazioni web e accesso remoto. Tenere separata la directory dati interna di Nextcloud dalle condivisioni SMB; usare External Storage per eventuali cartelle condivise, evitando modifiche dirette ai file interni di Nextcloud.

## Configurazione dischi

| Componente | Funzione |
|---|---|
| SSD 240 GB incluso | Sistema operativo e servizi di base, previo controllo SMART |
| 2 HDD NAS CMR da 8 TB (WD Red Plus o Seagate IronWolf) | RAID 1, 8 TB nominali utilizzabili |
| SSD NVMe 1 TB opzionale | Container, database, miniature e applicazioni |
| HDD esterno da almeno 8 TB | Backup indipendente, dimensionato anche per la retention |
| UPS opzionale | Protezione elettrica e spegnimento controllato |

Si può iniziare con due HDD da 4 TB per ridurre la spesa. Con due HDD da 8 TB si hanno 16 TB fisici e 8 TB nominali utilizzabili in RAID 1. Il RAID tollera il guasto di un disco, ma non sostituisce un backup. Prevedere copie versionate, almeno una copia fuori casa o offline, e test di ripristino. Monitorare SMART e temperature.

## Funzionalità

Nextcloud self-hosted: archiviazione e sincronizzazione file, caricamento foto da iPhone, calendari, contatti, condivisioni, Office e Talk (alcune funzioni necessitano di componenti o configurazioni aggiuntivi). Nessun abbonamento obbligatorio per il software base. Servizi futuri possibili: Immich, Jellyfin, Home Assistant, Vaultwarden, Pi-hole e Paperless-ngx.

Per l'accesso remoto verificare upload, CGNAT, HTTPS, autenticazione a due fattori e aggiornamenti. Valutare VPN per accesso privato; non esporre SMB direttamente su Internet.

## Preventivo orientativo

| Voce | Costo |
|---|---:|
| PC ricondizionato | 222,89 € |
| Due HDD NAS da 8 TB | 320–440 € |
| SSD NVMe 1 TB opzionale | 60–100 € |
| HDD esterno per backup | 140–220 € |
| UPS | 80–150 € |
| Licenze software base | 0 € |
| Totale con tutti gli accessori | 822,89–1.132,89 € |

Stime della discussione, non preventivi aggiornati o disponibilità garantite. A titolo di esempio, un assorbimento medio di 25 W per 24/7 equivale a 219 kWh/anno, circa 65,70 €/anno a 0,30 €/kWh. Misurare il consumo reale con tutti i dischi installati.

## Una macchina o due?

Un unico PC riduce costo iniziale, consumi e manutenzione, ma un guasto o riavvio ferma entrambi i servizi. Un NAS separato offre indipendenza ed espansione, a fronte di maggiore costo e complessità. Partire con una macchina; valutare un NAS dedicato se occorrono quattro o più HDD, maggiore capacità o continuità indipendente dei servizi.

## Checklist prima dell'acquisto

- [ ] Confermare prezzo finale, RAM e disposizione dei moduli.
- [ ] Verificare che sia realmente la versione Tower.
- [ ] Confermare presenza di due supporti HDD da 3,5", viti e cavi SATA dati/alimentazione.
- [ ] Verificare potenza e codice dell'alimentatore.
- [ ] Verificare tipo di SSD incluso (SATA o NVMe), salute SMART e slot M.2 disponibili.
- [ ] Verificare riavvio automatico dopo interruzione elettrica nel BIOS.
- [ ] Dimensionare archivio, backup e UPS in base ai dati effettivi.
- [ ] Installare e aggiornare il sistema, configurare RAID, condivisioni e Nextcloud.
- [ ] Testare accesso remoto, backup e ripristino prima di affidare dati importanti al server.

## Riferimenti

- [Nextcloud AIO](https://github.com/nextcloud/all-in-one)
- [Documentazione Nextcloud](https://docs.nextcloud.com/)
- [OpenMediaVault](https://www.openmediavault.org/)
- [HP PartSurfer](https://partsurfer.hp.com/)

## Decisione proposta

Acquistare un unico HP EliteDesk 800 G5 Tower, mantenere CPU e RAM, investire principalmente in dischi e backup. Nessun acquisto effettuato; compatibilità e costi finali restano da verificare.
