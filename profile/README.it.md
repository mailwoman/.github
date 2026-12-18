<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-1d40bc?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-334155?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-334155?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sister-software/mailwoman/main/docs/static/img/mailwoman-seal-magenta.svg">
    <img src="https://raw.githubusercontent.com/sister-software/mailwoman/main/docs/static/img/mailwoman-seal-navy.svg" alt="Mailwoman seal" width="88" height="88">
  </picture>
</p>

<h1 align="center">Mailwoman</h1>

<p align="center"><strong>Un parser di indirizzi postali calibrato e potenziato da recupero dati, geocoder e toolkit spaziale.</strong></p>

<p align="center">
  <a href="https://www.npmjs.com/package/mailwoman"><img alt="npm version" src="https://img.shields.io/npm/v/mailwoman?color=ff00b0&label=npm"></a>
  <a href="https://github.com/sister-software/mailwoman/actions/workflows/test.yml"><img alt="Tests" src="https://img.shields.io/github/actions/workflow/status/sister-software/mailwoman/test.yml?branch=main&label=tests"></a>
  <a href="https://www.bestpractices.dev/projects/13577"><img alt="OpenSSF Best Practices" src="https://www.bestpractices.dev/projects/13577/badge"></a>
  <img alt="license" src="https://img.shields.io/npm/l/mailwoman?color=663399">
  <img alt="node version" src="https://img.shields.io/node/v/mailwoman?color=339933">
</p>

<p align="center">
  <a href="https://github.com/sister-software/mailwoman"><strong>Repository principale</strong></a> ·
  <a href="https://earth.mailwoman.post">Demo live (Earth)</a> ·
  <a href="https://mailwoman.post">Documentazione</a> ·
  <a href="https://mailwoman.post/start">Per iniziare</a> ·
  <a href="https://huggingface.co/sister-software">Hugging Face</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/sister-software/mailwoman/main/docs/static/img/readme-terminal.svg" alt="Sessione di terminale che mostra npx mailwoman parse mentre converte un indirizzo in testo libero in componenti JSON strutturati" width="760">
</p>

> [!NOTE]
> **Cerchi il codice sorgente principale?** Il monorepo principale di Mailwoman si trova su [`sister-software/mailwoman`](https://github.com/sister-software/mailwoman), mantenuto da [Sister Software](https://github.com/sister-software). Questa organizzazione `mailwoman` ospita integrazioni autonome, strumenti satellite e i fork open-data letti dalle build dei gazetteer e delle basemap di Mailwoman.

Mailwoman trasforma indirizzi postali in testo libero in componenti etichettati e li risolve in coordinate WGS-84 su gazetteer SQLite con tracciamento della provenienza. Un piccolo etichettatore neurale di sequenze, non generativo, gestisce la grammatica degli indirizzi mentre le evidenze geografiche e postali raggiungono il modello come feature di input morbide anziché come sovrascritture rigide. Lo stesso runtime gira direttamente nel tuo processo in Node.js (ONNX Runtime) e nel browser (WebGPU o Rust `wasm32-simd128`), senza Elasticsearch, PostgreSQL o un'installazione libpostal da diversi gigabyte.

## Provalo

```sh
npx mailwoman parse "1600 Amphitheatre Parkway, Mountain View, CA 94043"
```

Installa la CLI, il runtime neurale e i pesi di base come pacchetto npm, oppure interroga direttamente l'endpoint ospitato compatibile con Photon:

```sh
npm install mailwoman
curl "https://photon.mailwoman.post/api?q=berlin&limit=3"
```

Consulta la [guida al primo parsing](https://mailwoman.post/start), il [riferimento della libreria](https://mailwoman.post/reference/library) e le [lingue e i paesi supportati](https://mailwoman.post/reference/support) per dettagli sull'uso e limiti di copertura.

## Cosa offre Mailwoman

- **Parsing e formattazione di indirizzi:** Etichettatura di sequenze BIO calibrata sui componenti postali (`house_number`, `street`, `locality`, `region`, `postcode`, `country` e tag di unità/luogo), abbinata a layout di formattazione per paese in `@mailwoman/codex`.
- **Geocodifica locale con provenienza:** Risoluzione su layer SQLite sigillati per confini amministrativi, codici postali, strade e registri nazionali degli indirizzi, restituendo attribuzione delle fonti e stato epistemico insieme alle coordinate.
- **Server HTTP nativi e drop-in:** API HTTP nativa senza prefisso (`@mailwoman/api`) con OGC API Common, Features, Search e DGGS Part 1 sulla porta `9895`, più server drop-in compatibili a livello di protocollo per [Nominatim](https://github.com/sister-software/mailwoman/tree/main/packages/nominatim) (`/search`, `/reverse`, `/status`), [Photon](https://github.com/sister-software/mailwoman/tree/main/packages/photon) (`/api`, `/reverse`) e [libpostal](https://github.com/sister-software/mailwoman/tree/main/packages/libpostal) (`/parse`, `/expand`), con annotazioni in stile OpenCage (`@mailwoman/annotations`).
- **Record matching e risoluzione di entità:** Blocking basato sulla geocodifica, punteggio Fellegi-Sunter e chiavi primarie stabili per gli indirizzi (`@mailwoman/match`, `@mailwoman/entity-resolution`, `@mailwoman/address-id`).
- **Punti di interesse e strumenti MCP:** Ricerca di luoghi e aggregazioni spaziali su layer sigillati di Overture Places, esposti agli agenti IA tramite stdio attraverso [`@mailwoman/mcp`](https://github.com/sister-software/mailwoman/tree/main/packages/mcp).

## Struttura dei repository

Il codice e i dati di Mailwoman si estendono su due organizzazioni GitHub con un confine netto tra il monorepo principale e i repository esterni.

### Monorepo principale (`sister-software/mailwoman`)

[`github.com/sister-software/mailwoman`](https://github.com/sister-software/mailwoman) è un monorepo Yarn 4 contenente 95 workspace (73 pacchetti npm pubblicati sotto `mailwoman`, `@mailwoman/*` e `create-mailwoman`) oltre a crate Cargo Rust per addestramento, tokenizzazione, tiling vettoriale e inferenza WebAssembly.

| Area | Pacchetti e crate rappresentativi | Ruolo |
| --- | --- | --- |
| Punto di ingresso e pipeline | `mailwoman`, `@mailwoman/normalize`, `@mailwoman/locale-hint`, `@mailwoman/kind-classifier`, `@mailwoman/phrase-grouper` | CLI, pipeline ad alto livello, pre-elaborazione deterministica e classificazione delle query |
| Runtime neurale e pesi | `@mailwoman/neural`, `@mailwoman/mtf`, `@mailwoman/neural-weights-*`, `packages/trainer` | Inferenza Rust e ONNX, kernel SIMD WebAssembly, pesi byte-stem e overlay linguistici |
| Gazetteer e layer spaziali | `@mailwoman/gazetteer`, `@mailwoman/resolver`, `@mailwoman/resolver-wof-sqlite`, `@mailwoman/postcode`, `@mailwoman/sqlite` | Builder Who's On First, risolutori SQLite, indici binari dei codici postali e manifest di provenienza |
| API native, drop-in e strumenti per agenti | `@mailwoman/api`, `@mailwoman/nominatim`, `@mailwoman/photon`, `@mailwoman/libpostal`, `@mailwoman/mcp` | Server HTTP e OGC API nativo, adattatori geocoder drop-in, annotazioni stile OpenCage e server MCP |
| Record matching e dati di riferimento | `@mailwoman/codex`, `@mailwoman/match`, `@mailwoman/entity-resolution`, `@mailwoman/address-id`, `@mailwoman/evidence` | Layout di indirizzi per paese, risoluzione di entità guidata da geocodifica e primitive di evidenza tipizzate |
| UI e basemap | `@mailwoman/react`, `@mailwoman/map-tui`, `packages/earth`, `packages/hrt` | Componenti React, renderer di mappe braille da terminale, PWA Earth e Hilbert Rust Tiler |

Consulta il [catalogo dei workspace](https://github.com/sister-software/mailwoman/blob/main/docs/engineering/reference/workspaces.mdx) per ogni pacchetto e crate nel monorepo.

### Questa organizzazione (`github.com/mailwoman`)

I repository esterni al monorepo — integrazioni desktop autonome, fork fissati di open data e mirror geospaziali upstream — sono mantenuti qui:

| Repository o gruppo | Numero | Scopo |
| --- | --- | --- |
| [`mailwoman/qgis`](https://github.com/mailwoman/qgis) | 1 | Plugin per QGIS 3.34+ / 4.x con algoritmi Processing, pannello Search & Inspect, filtro Locator e server locale gestito |
| [`mailwoman/pg_mailwoman`](https://github.com/mailwoman/pg_mailwoman) | 1 | Estensione PostgreSQL / PostGIS (`pgrx`) e worker di geocodifica dedicato |
| [`mailwoman/duckdb-mailwoman`](https://github.com/mailwoman/duckdb-mailwoman) | 1 | Estensione DuckDB per il parsing e la normalizzazione degli indirizzi direttamente in SQL |
| [`mailwoman/python-starter`](https://github.com/mailwoman/python-starter), [`mailwoman/rust-starter`](https://github.com/mailwoman/rust-starter) | 2 | Template di avvio Copier e `cargo-generate` basati su `mailwoman-client` |
| [`mailwoman/register-validate-action`](https://github.com/mailwoman/register-validate-action) | 1 | GitHub Action per la validazione offline in CI dei registri di indirizzi ISO 19160-3 |
| `mailwoman/whosonfirst-data-admin-*` | 261 | Fork fissati dei repository di luoghi amministrativi Who's On First usati da `mailwoman gazetteer build admin` |
| `mailwoman/whosonfirst-data-postalcode-*` | 213 | Fork fissati dei repository di codici postali Who's On First usati per costruire i layer dei codici postali |
| `mailwoman/whosonfirst-{sources,properties,placetypes,outcomes,data-deprecated}` | 5 | Repository Who's On First per metadati di tassonomia, proprietà, fonti e deprecazione |
| [`mailwoman/openaddresses`](https://github.com/mailwoman/openaddresses) | 1 | Fork delle definizioni di sorgenti OpenAddresses per l'acquisizione di registri nazionali degli indirizzi |
| [`mailwoman/basemaps`](https://github.com/mailwoman/basemaps) | 1 | Fork di Protomaps Basemaps usato per gli stili basemap di Earth e le build PMTiles |
| [`mailwoman/taginfo-projects`](https://github.com/mailwoman/taginfo-projects), [`mailwoman/awesome-openstreetmap`](https://github.com/mailwoman/awesome-openstreetmap) | 2 | Fork dei registri dell'ecosistema OpenStreetMap |

Quando i manifest dei gazetteer o le risposte OGC API di Mailwoman includono un link `via` verso `https://github.com/mailwoman`, quel link identifica i fork fissati di Who's On First ospitati qui.

## Dove altro si trova Mailwoman

- **Sito web e documentazione:** [mailwoman.post](https://mailwoman.post)
- **Geocoder nel browser (Earth):** [earth.mailwoman.post](https://earth.mailwoman.post)
- **Pacchetti npm:** [`mailwoman`](https://www.npmjs.com/package/mailwoman) e [`@mailwoman/*`](https://www.npmjs.com/org/mailwoman)
- **Pesi pre-addestrati, dataset e demo Space:** [huggingface.co/sister-software](https://huggingface.co/sister-software)
- **Mirror del codice sorgente nell'UE:** [gitlab.opencode.de/sister-software/mailwoman](https://gitlab.opencode.de/sister-software/mailwoman)
- **Cataloghi e riferimenti:** [Interoperable Europe OSS Catalogue](https://interoperable-europe.ec.europa.eu/eu-oss-catalogue/solutions/mailwoman) · [OpenStreetMap Wiki](https://wiki.openstreetmap.org/wiki/Mailwoman)

## Licenza ed editore

Mailwoman è sviluppato e mantenuto da **Nirrius, LLC, operante con il nome commerciale [Sister Software](https://sister.software)**.

Il software è distribuito con doppia licenza: **[AGPL-3.0-only](https://www.gnu.org/licenses/AGPL-3.0.html)** per uso open source e una **licenza commerciale** per distribuzioni closed-source o proprietarie. Contatta [hello@sister.software](mailto:hello@sister.software) per richieste di licenza commerciale o ingegneria.
