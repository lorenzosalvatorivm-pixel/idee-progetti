# Monitorare la brand awareness di uno studio di architettura su Google

## Obiettivo

Capire come cambia nel tempo l’interesse per lo studio osservando quanto spesso il suo sito compare nei risultati organici quando qualcuno lo cerca per nome. La metrica principale è il numero di impressioni di queste ricerche in Google Search Console. Copre le apparizioni del sito e risente sia della sua posizione sia dell’omissione delle query anonimizzate.

## Quali ricerche seguire

| Gruppo | Criterio | Esempio |
|---|---|---|
| Studio | Nome, dominio o variante riconoscibile, anche insieme a città, socio o progetto | “Studio Corte architetti” |
| Progettisti | Nome di un socio o progettista dello studio | Nome e cognome del fondatore |
| Progetti | Titolo distintivo di un’opera | Nome di un edificio pubblicato su una rivista |
| Scoperta generica | Ricerca di un servizio o di una tipologia di intervento | “studio architettura Torino” |

Tenere serie separate per studio, progettisti e progetti. Dare precedenza al gruppo Studio quando la query cita esplicitamente il brand. Per i nomi comuni, controllare le corrispondenze a mano. Ad esempio, per l’ipotetico Studio Corte, “corte interna” va esclusa dal conteggio del brand.

## Prima versione in Google Sheets

1. Identificare nome del brand, dominio e proprietà Search Console a cui si ha accesso.
2. Nel report Rendimento scegliere i risultati di ricerca Web ed esaminare le query degli ultimi tre mesi disponibili. Provare il filtro “Con brand” e verificarne i risultati. Se il filtro è assente o impreciso, usare un filtro personalizzato con le varianti riconosciute.
3. Creare un grafico settimanale e mostrare le impressioni del gruppo Studio negli ultimi 28 giorni, accanto al valore dei 28 giorni precedenti e alla variazione. Affiancare clic e posizione media per interpretare eventuali cambiamenti di visibilità.
4. Annotare le date di pubblicazioni, premi, mostre e inaugurazioni. Dopo l’uscita di un articolo, osservare se aumentano le impressioni per il nome del progetto, dello studio o per entrambi. La coincidenza temporale suggerisce un’ipotesi da verificare.

## Automazione

Dopo la verifica manuale, usare Google Apps Script con accesso in sola lettura alla Search Console API. Ogni settimana lo script recupera i dati giornalieri, applica i filtri e aggiorna il foglio e il grafico. Conservare in una scheda le regole e le varianti accettate per poterle correggere e ricalcolare lo storico disponibile.

## Documentazione Google

- [Dimensioni, query anonimizzate e filtro per brand](https://support.google.com/webmasters/answer/17011259?hl=it)
- [Filtrare e confrontare i dati di rendimento](https://support.google.com/webmasters/answer/17011165?hl=it)
- [Search Analytics API](https://developers.google.com/webmaster-tools/v1/searchanalytics/query?hl=it)
