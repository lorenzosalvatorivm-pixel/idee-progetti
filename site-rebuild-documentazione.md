# Reverse engineering di siti JavaScript — Tool CLI e ricostruzione locale

## Obiettivo

Scaricare un sito realizzato con React, Vue, Angular, Next.js, Nuxt o altri framework JavaScript, analizzarlo e ricostruirlo in locale, andando oltre wget e HTTrack.

## Livelli di clonazione

- Copia statica: HTML, CSS, JavaScript, immagini, font e asset.
- Replica funzionale: navigazione, rendering dinamico, chiamate API e interazioni.
- Ricostruzione del progetto: componenti, sorgenti, routing, dipendenze npm e struttura del framework.

Il terzo livello è il più complesso: il server normalmente distribuisce codice compilato e non il progetto originale.

## Tool CLI

| Tool | Funzione |
| --- | --- |
| [UnmapJS](https://github.com/intelseclab/unmapjs) | Recupero dei sorgenti dalle source map |
| [Webcrack](https://github.com/j4k0xb/webcrack) | Unbundling e deoffuscamento JavaScript |
| [Web Mirror](https://github.com/moarbetsy/web_mirror) | Download di siti dinamici tramite Playwright |
| [Browsertrix](https://github.com/webrecorder/browsertrix-crawler) | Archiviazione e replay di siti dinamici e risposte HTTP |
| [Playwright](https://playwright.dev/) | Intercettazione di richieste, risposte API e risorse dinamiche |

### 1. UnmapJS — recupero dei sorgenti

Recupera la struttura dei file originali quando le source map contengono le informazioni necessarie. Utile con React, Next.js, Vite, Webpack, Rollup e Turbopack.

```bash
pip install unmapjs
unmapjs --url https://example.com \
  -o ./recovered-source \
  --include-node-modules \
  --verbose
```

### 2. Webcrack — reverse engineering dei bundle

Utilizzabile anche senza source map. Separa moduli Webpack e Browserify, deoffusca JavaScript e rende leggibile il codice minificato. Non garantisce il recupero esatto dei sorgenti originali.

```bash
npm install -g webcrack@latest
webcrack bundle.js -o ./unpacked
```

### 3. Web Mirror — download dinamico

Utilizza Playwright per eseguire JavaScript, scaricare risorse e riscrivere i riferimenti verso i file locali.

```bash
git clone https://github.com/moarbetsy/web_mirror.git
cd web_mirror
```

Dopo aver installato le dipendenze indicate nel repository:

```bash
python web_mirror.py \
  --crawl \
  --sitemap-seed \
  --render-js \
  --external \
  https://example.com ./output
```

## Pipeline proposta

1. URL del sito: rilevamento del framework e del bundler.
2. Playwright: acquisizione di asset, DOM, routing e risposte API.
3. UnmapJS: recupero di sorgenti e source map.
4. Webcrack: unbundling e deoffuscamento.
5. Ricostruzione del progetto: dipendenze, configurazioni, routing e mock API.
6. Avvio locale del progetto ricostruito:

```bash
npm install && npm run dev
```

## Cosa è recuperabile

| Risorsa | Recuperabilità |
| --- | --- |
| HTML e CSS | Sì |
| JavaScript compilato | Sì |
| Immagini, font, SVG | Se accessibili |
| Componenti React/Vue originali | Con source map adeguate |
| TypeScript originale | Con source map adeguate |
| Routing | In buona parte |
| Risposte JSON delle API | Se accessibili |
| package.json | Da ricostruire |
| Backend Node.js | No, salvo accesso ai sorgenti |
| Database | No |
| Logica SSR non esposta | No |

## Proposta di CLI all-in-one: site-rebuild

Interfaccia ipotetica per orchestrare l'intero processo:

```bash
site-rebuild https://example.com \
  --deep \
  --detect-framework \
  --extract-sources \
  --unbundle \
  --download-assets \
  --record-api \
  --mock-backend \
  --rebuild-project
```

Struttura di output prevista:

```txt
recovered-site/
├── package.json
├── vite.config.js
├── src/
│   ├── components/
│   ├── pages/
│   ├── hooks/
│   ├── services/
│   └── App.jsx
├── public/
│   └── assets/
├── mock-api/
├── original-bundles/
├── sourcemaps/
└── README.md
```

Stack suggerito: Node.js, Playwright, Webcrack, parsing AST ed eventuale agente AI per la ricostruzione dei componenti.

## Limiti e verifiche

- site-rebuild è una proposta di sviluppo, non un tool esistente.
- I comandi riportati sono quelli discussi nella conversazione: non sono stati testati in pratica; verificare la sintassi e le dipendenze sui rispettivi repository prima dell'esecuzione.
- La ricostruzione automatica di un progetto originale completo non è garantita. Backend, database, segreti e logica server non esposta non sono recuperabili dal solo frontend.
- Utilizzare esclusivamente su siti propri o per i quali si dispone dell'autorizzazione alla riproduzione.

Fonte: conversazione ChatGPT sulla ricostruzione locale di applicazioni JavaScript; link ai repository e alla documentazione nella tabella dei tool.

Pagina originale: [Notion](https://app.notion.com/p/425a54edd73381828730e5fe635a578b?pvs=204).