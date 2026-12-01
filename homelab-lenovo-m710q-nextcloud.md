# Homelab iniziale — Lenovo ThinkCentre M710q + Nextcloud

Data: 1 dicembre 2026. Stato: candidato all'acquisto, non acquistato.

## Cambio di direzione
Questa proposta sostituisce la fase iniziale del [progetto NAS + Nextcloud](server-domestico-nextcloud-nas.md), che rimane come riferimento futuro. Niente NAS dedicato o RAID nella prima fase: obiettivo imparare Linux, container, reti e self-hosting con un mini PC economico.

## Macchina da attenzionare
[Lenovo ThinkCentre M710q Tiny — eBay, articolo 147641457859](https://www.ebay.it/itm/147641457859).
Venditore professionale lenyngar, 100% feedback positivi (931), 5 disponibili e 38 venduti nella rilevazione della pagina. Prezzo 66,11 € + 16,97 € di spedizione dalla Spagna = 83,08 €, da riconfermare al checkout. Reso entro 30 giorni a carico del venditore. Durata della garanzia commerciale non esplicitata nella descrizione.
CPU i5-6500T, 4 core/4 thread, 2,5–3,1 GHz, TDP 35 W; RAM 8 GB DDR4; SSD 128 GB; alimentatore 65 W; Gigabit Ethernet; formato 1 litro.
[Lenovo PSREF ufficiale](https://psref.lenovo.com/syspool/Sys/PDF/ThinkCentre/ThinkCentre_M710_Tiny/ThinkCentre_M710_Tiny_Spec.pdf): massimo 32 GB, due SO-DIMM, DDR4-2400 con riduzione automatica a 2133 MT/s per i5-6500T; SATA 2,5 pollici e M.2 PCIe NVMe. Verificare cavo/supporto SATA, tipo SSD incluso e modello esatto. L'inserzione indica 8 GB come massimo, in contrasto con PSREF: chiedere conferma prima di acquistare RAM.

## RAM
Obiettivo eventuale 32 GB con 2 x 16 GB DDR4 SO-DIMM 260 pin, 1,2 V, non-ECC, unbuffered, JEDEC 2133/2400 (preferibilmente 2Rx8). Non DIMM desktop, DDR3 o DDR5. Modelli da cercare: Crucial CT2K16G4SFD824A, Kingston KVR24S17D8/16 (due moduli), Samsung M471A2K43BB1-CRC (due moduli), SK hynix HMA82GS6AFR8N-UH (due moduli).
- [eBay SURPLUS24 kit usato 2x16 GB](https://www.ebay.it/itm/257638017400): 99,90 € rilevati, spedizione e disponibilità da riconfermare.
- [Crucial kit 32 GB su Idealo](https://www.idealo.it/confronta-prezzi/5701447/crucial-32gb-kit-so-dimm-ddr4-2400-cl17-ct2k16g4sfd824a.html): 229,99 € rilevati.
- [eBay ricerca kit SO-DIMM 32 GB](https://www.ebay.it/sch/i.html?_nkw=32gb+2x16+ddr4+2400+sodimm).
- [Kingston scheda tecnica prodotto](https://www.kingston.com/it/memory/search/discontinuedmodels?partid=KVR24S17D8%2F16).
Prezzi non garantiti. PC + kit usato = 182,98 € prima della spedizione RAM. Evitare kit nuovi costosi: partire con 8 GB, passare a 16 se necessario, 32 per più VM. Verificare se gli 8 GB sono 1x8 o 2x4. Confrontare anche mini PC più recenti già con 32 GB.

## Architettura e roadmap
1. Test hardware, SMART SSD, Memtest86+, temperature, BIOS senza password e aggiornamenti disponibili.
2. Installare Debian stable o Ubuntu Server LTS direttamente; Docker Engine e Nextcloud AIO ufficiale. Nessuna licenza obbligatoria. Proxmox come alternativa didattica, con VM Linux per Docker, preferibilmente dopo upgrade RAM.
3. Nextcloud per file, sincronizzazione, foto e calendari. 8 GB sufficienti per uso domestico leggero; 16 GB utili per Office, servizi aggiuntivi; 32 GB per più VM. CPU a quattro thread limita carichi simultanei, indicizzazione e transcodifica. Non promettere prestazioni per molti utenti.
4. SSD 128 GB per test; aggiungere SSD 1 TB per dati reali, verificando interfaccia e spazio disponibile. Backup separato e versionato, test ripristino; non esporre dati importanti senza backup.
5. Accesso inizialmente LAN; poi VPN o HTTPS configurato correttamente, autenticazione a due fattori, aggiornamenti, verifica CGNAT e upload. Non esporre interfacce amministrative.
6. Aggiungere gradualmente Pi-hole, Home Assistant, Vaultwarden, Paperless-ngx; Immich e Jellyfin solo dopo verifica risorse.
7. NAS rinviato: eventuale macchina separata in futuro, non necessario per iniziare.

## Decisione
Acquisto candidato valido a 83,08 € se confermate condizioni e dotazione. Prima usare RAM e SSD inclusi, poi misurare risorse e decidere upgrade. Nessun acquisto effettuato.
Riferimenti: [Nextcloud AIO](https://github.com/nextcloud/all-in-one), [Nextcloud documentazione](https://docs.nextcloud.com/), [Proxmox](https://www.proxmox.com/).


## Alternativa da attenzionare — Lenovo ThinkStation P310 Tower
- [Inserzione eBay 298623076783](https://www.ebay.it/itm/298623076783).
- Configurazione riportata nello screenshot: Intel Core i7-6700, 3,4 GHz, 8 GB RAM, SSD 256 GB, masterizzatore DVD, formato Tower.
- Venditore pcline24, 99,9% feedback positivi su 224.073 feedback nello screenshot.
- CPU 4 core / 8 thread, turbo 4,0 GHz, TDP 65 W. RAM DDR4 desktop fino a 64 GB su quattro slot secondo le specifiche del modello; verificare codice macchina e moduli supportati. Con i7 utilizzare memoria non-ECC compatibile.
- Maggiore espandibilità rispetto al M710q: due vani interni da 3,5" e possibilità di adattatori nei vani ottici; verificare supporti, cablaggi e porte effettivamente disponibili. Eventuale NVMe tramite adattatore PCIe, verificando supporto di avvio.
- Adatto a Nextcloud, Docker e Proxmox; partire con 8 GB e valutare 16–32 GB per servizi simultanei. Più ingombrante e potenzialmente più energivoro del Tiny; misurare consumi alla presa.
- Soglie indicative di convenienza, spedizione inclusa: sotto 80 € eccellente, 80–110 € ottimo, 110–140 € buono, 140–160 € accettabile, oltre 160 € meno interessante. Intorno a 100 € è un'alternativa concreta al M710q da 83,08 €.
- Prezzo effettivo, disponibilità, spedizione e garanzia non verificati: la pagina eBay non è risultata accessibile e il prezzo non compare nello screenshot. Nessun acquisto effettuato.
- Il progetto resta un homelab iniziale, senza NAS dedicato; i vani aggiuntivi rappresentano soltanto una possibilità futura.

## Specifiche dichiarate dal venditore — P310 (30AT)
Fonte: descrizione dell'inserzione [eBay 298623076783](https://www.ebay.it/itm/298623076783), screenshot fornito il 1 dicembre 2026.

Condizioni dichiarate: usato in perfetto stato di funzionamento, possibili lievi segni di utilizzo.

| Voce | Specifica |
|---|---|
| Produttore e modello | Lenovo ThinkStation P310 |
| Codice macchina | 30AT |
| Formato e colore | Desktop Tower, nero |
| Dimensioni (L × A × P) | 175 × 376 × 395 mm |
| Peso | 7,75 kg |
| CPU | Intel Core i7-6700, 3,4 GHz |
| RAM | 8 GB DDR4 |
| Archiviazione | 1 × SSD SATA 256 GB |
| Interfaccia dischi | SATA |
| Grafica | Intel HD Graphics integrata |
| Alimentatore | 400 W nominali |
| Consegna | Senza cavo di alimentazione |

Nello screenshot risultano 4 venduti e 7 disponibili; disponibilità soggetta a variazione. Prezzo, spedizione e garanzia non visibili. Disposizione RAM e salute SMART dell'SSD non dichiarate. Verificare anche supporti e cavi per dischi aggiuntivi. La potenza nominale dell'alimentatore non rappresenta il consumo effettivo: misurarlo alla presa prima di stimare i costi 24/7. Resta candidato per l'homelab con Nextcloud, Docker e Proxmox; soglia obiettivo 80–110 € spedito, eventuale espansione RAM a 32–64 GB da verificare in base alla compatibilità. NAS rinviato.

## Alternativa da attenzionare — HP EliteDesk 800 G5 Tower i5
Fonte: screenshot eBay del 1 dicembre 2026. Titolo: "*3 anni di garanzia* HP EliteDesk 800 G5 TWR i5 9 generazione 16 ...". Prezzo, venditore e URL diretto non visibili; da acquisire.
- CPU Intel Core i5 di nona generazione; modello esatto non dichiarato (presumibilmente sei core/sei thread).
- RAM 16 GB DDR4 e SSD apparentemente 240 GB (titolo parzialmente coperto).
- Piattaforma Tower Q370, quattro DIMM, capacità massima indicativa 128 GB, due M.2 e due vani 3,5 pollici secondo le specifiche già raccolte per la famiglia G5; verificare configurazione.
- Garanzia triennale dichiarata nel titolo; verificare condizioni.
- Ottimo per Nextcloud, Docker e Proxmox; soglia obiettivo 120–150 € spedito, 150–180 € ancora interessante; confrontare con G5 i7/32 GB a 222,89 €.
- Nessun NAS necessario nella fase iniziale.

## Classifica tecnica e registro delle alternative (1 dicembre 2026)
Ordine orientativo per capacità di elaborazione, RAM inclusa, espandibilità e idoneità a homelab con Nextcloud e più servizi; non è una graduatoria di benchmark né di convenienza certa. Prezzi storici della discussione, non riconfermati. Per offerte con prezzo o modello incompleto, posizione provvisoria.

| Posizione indicativa | Configurazione valutata | Prezzo discusso | Nota |
|---|---|---|---|
| 1 | HP EliteDesk 800 G5 Tower i7-9700, 32 GB, SSD 240 GB | 222,89 € spedito | Migliore configurazione completa; [progetto originale](server-domestico-nextcloud-nas.md), URL annuncio mancante |
| 2 | Dell OptiPlex 7070 i7-9700, 32 GB, SSD 2 TB | 450 € | Costoso; formato da verificare |
| 3 | Lenovo ThinkStation presumibile P330 Tower i7-9700, 8 GB, SSD 240 GB | 309,99 € | Poco conveniente; modello esatto da confermare |
| 4 | HP Tower eXtremeBit i7-9700, 8 GB, SSD 512 GB | 309,99 € | Costoso; modello da confermare |
| 5 | Dell OptiPlex 3070 MT i7-9700, 8 GB, SSD 256 GB | 230 € | Alternativa, RAM da espandere |
| 6 | Dell Precision 3630 i7-8700, 32 GB, SSD 512 GB | 409,77 € | Risultava esaurito; prezzo alto |
| 7 | HP EliteDesk 800 G5 Tower i5 9a gen, 16 GB | N.D. | Nuovo candidato; garanzia 3 anni dichiarata |
| 8 | Lenovo ThinkStation P310 i7-6700, 8 GB, SSD 256 GB | N.D. | Interessante a 80–110 € |
| 9 | Macchina non identificata i7 6a gen, 16 GB, disco 250 GB | 295,14 € | Sconsigliata; CPU e tipo disco da confermare |
| 10 | Lenovo M710q i5-6500T, 8 GB, SSD 128 GB | 83,08 € spedito | Miglior ingresso economico |
| 11 | Lenovo M73 SFF i5 4a gen, 8 GB, SSD 256 GB | 155 € | Poco conveniente |

Le altre offerte HP G5 i7 con 8/16/32 GB e SSD diversi discusse in chat non costituiscono nuovi modelli; prezzi da circa 379 € in su o disponibilità non confermata, quindi inferiori per convenienza al G5 i7 originale.

### Modelli suggeriti per ulteriori ricerche (non offerte selezionate)
Lenovo M720q i5-8500T, M920q i5-8500T/i7-8700T, M90q Gen 1 i5-10500T; HP EliteDesk 800 G4 Mini i5-8500T, 800 G5 Mini i5-9500T/i7-9700T; Dell OptiPlex 7060/7070 Micro. I mini con sei core o più sono particolarmente interessanti per consumi e virtualizzazione; cercare 16–32 GB già inclusi. Altri Tower suggeriti: HP 800 G4/G6, Dell 7060/7070 MT, Precision 3640, Lenovo M910t/M920t/M720t. Non graduati come offerte in assenza di prezzo e configurazione completi.

### Decisione d'acquisto
Per iniziare al minimo costo: M710q a 83,08 €, senza upgrade immediato. Per 32 GB e più VM: HP G5 i7 a 222,89 € se ancora disponibile. Il G5 i5 con garanzia triennale può essere il miglior compromesso se costa circa 150 €; P310 interessante intorno a 100 €. Consumi effettivi da misurare, prezzi e garanzie da verificare. Classifica tecnica distinta dalla convenienza economica.
