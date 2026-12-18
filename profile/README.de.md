<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-1d40bc?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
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

<p align="center"><strong>Ein kalibrierter, retrieval-gestützter Postadressen-Parser, Geocoder und räumliches Toolkit.</strong></p>

<p align="center">
  <a href="https://www.npmjs.com/package/mailwoman"><img alt="npm version" src="https://img.shields.io/npm/v/mailwoman?color=ff00b0&label=npm"></a>
  <a href="https://github.com/sister-software/mailwoman/actions/workflows/test.yml"><img alt="Tests" src="https://img.shields.io/github/actions/workflow/status/sister-software/mailwoman/test.yml?branch=main&label=tests"></a>
  <a href="https://www.bestpractices.dev/projects/13577"><img alt="OpenSSF Best Practices" src="https://www.bestpractices.dev/projects/13577/badge"></a>
  <img alt="license" src="https://img.shields.io/npm/l/mailwoman?color=663399">
  <img alt="node version" src="https://img.shields.io/node/v/mailwoman?color=339933">
</p>

<p align="center">
  <a href="https://github.com/sister-software/mailwoman"><strong>Haupt-Repository</strong></a> ·
  <a href="https://earth.mailwoman.post">Live-Demo (Earth)</a> ·
  <a href="https://mailwoman.post">Dokumentation</a> ·
  <a href="https://mailwoman.post/start">Erste Schritte</a> ·
  <a href="https://huggingface.co/sister-software">Hugging Face</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/sister-software/mailwoman/main/docs/static/img/readme-terminal.svg" alt="Terminalsitzung, die zeigt, wie npx mailwoman parse eine Freitextadresse in strukturierte JSON-Komponenten umwandelt" width="760">
</p>

> [!NOTE]
> **Suchen Sie den zentralen Quellcode?** Das Haupt-Monorepo von Mailwoman liegt unter [`sister-software/mailwoman`](https://github.com/sister-software/mailwoman) und wird von [Sister Software](https://github.com/sister-software) gepflegt. Diese Organisation `mailwoman` hostet eigenständige Integrationen, Satelliten-Tools und die Open-Data-Forks, die Mailwomans Gazetteer- und Basemap-Builds einlesen.

Mailwoman zerlegt Freitext-Postadressen in gekennzeichnete Komponenten und löst sie anhand herkunftsverfolgter SQLite-Gazetteers in WGS-84-Koordinaten auf. Ein kleiner, nicht-generativer neuronaler Sequenz-Labeler übernimmt die Adressgrammatik, während Gazetteer- und Postbelege dem Modell als weiche Eingabemerkmale statt als harte Überschreibungen zugeführt werden. Dieselbe Laufzeitumgebung läuft direkt in Ihrem Prozess unter Node.js (ONNX Runtime) und im Browser (WebGPU oder Rust `wasm32-simd128`) – ohne Elasticsearch, PostgreSQL oder eine mehrere Gigabyte große libpostal-Installation.

## Ausprobieren

```sh
npx mailwoman parse "1600 Amphitheatre Parkway, Mountain View, CA 94043"
```

Installieren Sie die CLI, die neuronale Laufzeitumgebung und die Basisgewichte als npm-Paket, oder fragen Sie den gehosteten Photon-kompatiblen Endpunkt direkt ab:

```sh
npm install mailwoman
curl "https://photon.mailwoman.post/api?q=berlin&limit=3"
```

Einzelheiten zur Verwendung und zur Abdeckung finden Sie im [Einstieg zum ersten Parse](https://mailwoman.post/start), in der [Bibliotheksreferenz](https://mailwoman.post/reference/library) und in den [unterstützten Sprachen und Ländern](https://mailwoman.post/reference/support).

## Was Mailwoman bietet

- **Adressen parsen und formatieren:** Kalibriertes BIO-Sequenz-Labeling für Postkomponenten (`house_number`, `street`, `locality`, `region`, `postcode`, `country` sowie Einheiten- und Orts-Tags), kombiniert mit länderspezifischen Formatierungslayouts in `@mailwoman/codex`.
- **Lokale Geokodierung mit Herkunftsnachweis:** Auflösung gegen versiegelte SQLite-Ebenen für Verwaltungsgrenzen, Postleitzahlen, Straßen und nationale Adressregister, die neben Koordinaten auch Quellenangaben und epistemischen Status zurückgibt.
- **Native und Drop-in-HTTP-Server:** Präfixfreie native HTTP-API (`@mailwoman/api`) mit OGC API Common, Features, Search und DGGS Part 1 auf Port `9895`, sowie protokollkompatible Drop-in-Server für [Nominatim](https://github.com/sister-software/mailwoman/tree/main/packages/nominatim) (`/search`, `/reverse`, `/status`), [Photon](https://github.com/sister-software/mailwoman/tree/main/packages/photon) (`/api`, `/reverse`) und [libpostal](https://github.com/sister-software/mailwoman/tree/main/packages/libpostal) (`/parse`, `/expand`) mit Annotationen im OpenCage-Stil (`@mailwoman/annotations`).
- **Datensatzabgleich und Entitätsauflösung:** Geokodierungsbasiertes Blocking, Fellegi-Sunter-Scoring und stabile Adress-Primärschlüssel (`@mailwoman/match`, `@mailwoman/entity-resolution`, `@mailwoman/address-id`).
- **Points of Interest und MCP-Werkzeuge:** Orts- und Veranstaltungsortsuche sowie räumliche Aggregationen über versiegelte Overture-Places-Ebenen, die KI-Agenten über stdio durch [`@mailwoman/mcp`](https://github.com/sister-software/mailwoman/tree/main/packages/mcp) bereitgestellt werden.

## Repository-Struktur

Code und Daten von Mailwoman verteilen sich auf zwei GitHub-Organisationen mit einer klaren Grenze zwischen dem Kern-Monorepo und externen Repositories.

### Kern-Monorepo (`sister-software/mailwoman`)

[`github.com/sister-software/mailwoman`](https://github.com/sister-software/mailwoman) ist ein Yarn-4-Monorepo mit 95 Workspaces (73 veröffentlichte npm-Pakete unter `mailwoman`, `@mailwoman/*` und `create-mailwoman`) sowie Rust-Cargo-Crates für Training, Tokenisierung, Vektor-Tiling und WebAssembly-Inferenz.

| Bereich | Repräsentative Pakete und Crates | Rolle |
| --- | --- | --- |
| Einstiegspunkt und Pipeline | `mailwoman`, `@mailwoman/normalize`, `@mailwoman/locale-hint`, `@mailwoman/kind-classifier`, `@mailwoman/phrase-grouper` | CLI, High-Level-Pipeline, deterministische Vorverarbeitung und Anfrageklassifizierung |
| Neuronale Laufzeit und Gewichte | `@mailwoman/neural`, `@mailwoman/mtf`, `@mailwoman/neural-weights-*`, `packages/trainer` | Rust- und ONNX-Inferenz, WebAssembly-SIMD-Kernel, Byte-Stem-Gewichte und Sprach-Overlays |
| Gazetteer und räumliche Ebenen | `@mailwoman/gazetteer`, `@mailwoman/resolver`, `@mailwoman/resolver-wof-sqlite`, `@mailwoman/postcode`, `@mailwoman/sqlite` | Who's-On-First-Builder, SQLite-Resolver, binäre Postleitzahlenindizes und Herkunftsmanifeste |
| Native APIs, Drop-ins und Agenten-Tools | `@mailwoman/api`, `@mailwoman/nominatim`, `@mailwoman/photon`, `@mailwoman/libpostal`, `@mailwoman/mcp` | Nativer HTTP- und OGC-API-Server, Drop-in-Geocoder-Adapter, Annotationen im OpenCage-Stil und MCP-Server |
| Datensatzabgleich und Referenzdaten | `@mailwoman/codex`, `@mailwoman/match`, `@mailwoman/entity-resolution`, `@mailwoman/address-id`, `@mailwoman/evidence` | Länder-Adresslayouts, geokodierungsbasierte Entitätsauflösung und typisierte Beleg-Primitive |
| UI und Basemaps | `@mailwoman/react`, `@mailwoman/map-tui`, `packages/earth`, `packages/hrt` | React-Komponenten, Terminal-Braille-Kartenrenderer, Earth-PWA und Hilbert Rust Tiler |

Im [Workspace-Katalog](https://github.com/sister-software/mailwoman/blob/main/docs/engineering/reference/workspaces.mdx) finden Sie jedes Paket und jedes Crate im Monorepo.

### Diese Organisation (`github.com/mailwoman`)

Repositories, die außerhalb des Monorepos leben – eigenständige Desktop-Integrationen, gepinnte Open-Data-Forks und vorgelagerte Geodaten-Mirrors – werden hier gepflegt:

| Repository oder Gruppe | Anzahl | Zweck |
| --- | --- | --- |
| [`mailwoman/qgis`](https://github.com/mailwoman/qgis) | 1 | QGIS-3.34+- / 4.x-Plugin mit Processing-Algorithmen, Search-&-Inspect-Dock, Locator-Filter und verwaltetem lokalem Server |
| [`mailwoman/pg_mailwoman`](https://github.com/mailwoman/pg_mailwoman) | 1 | PostgreSQL- / PostGIS-Erweiterung (`pgrx`) und begleitender Geokodierungs-Worker |
| [`mailwoman/duckdb-mailwoman`](https://github.com/mailwoman/duckdb-mailwoman) | 1 | DuckDB-Erweiterung zum Parsen und Normalisieren von Adressen direkt in SQL |
| [`mailwoman/python-starter`](https://github.com/mailwoman/python-starter), [`mailwoman/rust-starter`](https://github.com/mailwoman/rust-starter) | 2 | Copier- und `cargo-generate`-Starter-Vorlagen mit `mailwoman-client` |
| [`mailwoman/register-validate-action`](https://github.com/mailwoman/register-validate-action) | 1 | GitHub Action zur Offline-Validierung von Adressregistern nach ISO 19160-3 in CI |
| `mailwoman/whosonfirst-data-admin-*` | 261 | Gepinnte Forks von Who's-On-First-Repositories für Verwaltungsorte, verwendet von `mailwoman gazetteer build admin` |
| `mailwoman/whosonfirst-data-postalcode-*` | 213 | Gepinnte Forks von Who's-On-First-Postleitzahlen-Repositories zum Aufbau von Postleitzahlenebenen |
| `mailwoman/whosonfirst-{sources,properties,placetypes,outcomes,data-deprecated}` | 5 | Who's-On-First-Repositories für Taxonomie-, Eigenschafts-, Quellen- und Veraltungsmetadaten |
| [`mailwoman/openaddresses`](https://github.com/mailwoman/openaddresses) | 1 | Fork der OpenAddresses-Quellendefinitionen für den Import nationaler Adressregister |
| [`mailwoman/basemaps`](https://github.com/mailwoman/basemaps) | 1 | Fork von Protomaps Basemaps für Earth-Basemap-Stile und PMTiles-Builds |
| [`mailwoman/taginfo-projects`](https://github.com/mailwoman/taginfo-projects), [`mailwoman/awesome-openstreetmap`](https://github.com/mailwoman/awesome-openstreetmap) | 2 | Forks von OpenStreetMap-Ökosystem-Verzeichnissen |

Wenn Gazetteer-Manifeste oder OGC-API-Antworten von Mailwoman einen `via`-Link auf `https://github.com/mailwoman` enthalten, verweist dieser Link auf die hier gehosteten gepinnten Who's-On-First-Forks.

## Wo Mailwoman außerdem zu finden ist

- **Website und Dokumentation:** [mailwoman.post](https://mailwoman.post)
- **Browser-Geocoder (Earth):** [earth.mailwoman.post](https://earth.mailwoman.post)
- **npm-Pakete:** [`mailwoman`](https://www.npmjs.com/package/mailwoman) und [`@mailwoman/*`](https://www.npmjs.com/org/mailwoman)
- **Vortrainierte Gewichte, Datensätze und Space-Demo:** [huggingface.co/sister-software](https://huggingface.co/sister-software)
- **EU-Quellcode-Mirror:** [gitlab.opencode.de/sister-software/mailwoman](https://gitlab.opencode.de/sister-software/mailwoman)
- **Kataloge und Referenzen:** [Interoperable Europe OSS Catalogue](https://interoperable-europe.ec.europa.eu/eu-oss-catalogue/solutions/mailwoman) · [OpenStreetMap Wiki](https://wiki.openstreetmap.org/wiki/Mailwoman)

## Lizenz und Herausgeber

Mailwoman wird entwickelt und gepflegt von **Nirrius, LLC, geschäftlich tätig als [Sister Software](https://sister.software)**.

Die Software ist dual lizenziert unter **[AGPL-3.0-only](https://www.gnu.org/licenses/AGPL-3.0.html)** für Open-Source-Nutzung sowie unter einer **kommerziellen Lizenz** für Closed-Source- oder proprietäre Einsätze. Wenden Sie sich für kommerzielle Lizenzierung oder technische Anfragen an [hello@sister.software](mailto:hello@sister.software).
