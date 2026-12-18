<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-1d40bc?style=flat-square" alt="Français"></a>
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

<p align="center"><strong>Un analyseur d'adresses postales calibré et augmenté par récupération, géocodeur et boîte à outils spatiale.</strong></p>

<p align="center">
  <a href="https://www.npmjs.com/package/mailwoman"><img alt="npm version" src="https://img.shields.io/npm/v/mailwoman?color=ff00b0&label=npm"></a>
  <a href="https://github.com/sister-software/mailwoman/actions/workflows/test.yml"><img alt="Tests" src="https://img.shields.io/github/actions/workflow/status/sister-software/mailwoman/test.yml?branch=main&label=tests"></a>
  <a href="https://www.bestpractices.dev/projects/13577"><img alt="OpenSSF Best Practices" src="https://www.bestpractices.dev/projects/13577/badge"></a>
  <img alt="license" src="https://img.shields.io/npm/l/mailwoman?color=663399">
  <img alt="node version" src="https://img.shields.io/node/v/mailwoman?color=339933">
</p>

<p align="center">
  <a href="https://github.com/sister-software/mailwoman"><strong>Dépôt principal</strong></a> ·
  <a href="https://earth.mailwoman.post">Démo en direct (Earth)</a> ·
  <a href="https://mailwoman.post">Documentation</a> ·
  <a href="https://mailwoman.post/start">Démarrage rapide</a> ·
  <a href="https://huggingface.co/sister-software">Hugging Face</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/sister-software/mailwoman/main/docs/static/img/readme-terminal.svg" alt="Session de terminal montrant npx mailwoman parse transformant une adresse en texte libre en composants JSON structurés" width="760">
</p>

> [!NOTE]
> **Vous cherchez le code source principal ?** Le monorepo principal de Mailwoman se trouve sur [`sister-software/mailwoman`](https://github.com/sister-software/mailwoman), maintenu par [Sister Software](https://github.com/sister-software). Cette organisation `mailwoman` héberge des intégrations autonomes, des outils satellites et les forks de données ouvertes utilisés par les builds de gazetteers et de fonds de carte de Mailwoman.

Mailwoman transforme les adresses postales en texte libre en composants étiquetés et les résout en coordonnées WGS-84 à l'aide de gazetteers SQLite avec traçabilité de provenance. Un petit modèle neuronal d'étiquetage de séquences, non génératif, gère la grammaire des adresses tandis que les indices géographiques et postaux alimentent le modèle comme variables d'entrée souples plutôt que comme remplacements stricts. Le même moteur s'exécute dans votre propre processus sous Node.js (ONNX Runtime) et dans le navigateur (WebGPU ou Rust `wasm32-simd128`), sans Elasticsearch, PostgreSQL ni installation libpostal de plusieurs gigaoctets.

## Essayer

```sh
npx mailwoman parse "1600 Amphitheatre Parkway, Mountain View, CA 94043"
```

Installez la CLI, le moteur neuronal et les poids de base en tant que paquet npm, ou interrogez directement le point de terminaison hébergé compatible Photon :

```sh
npm install mailwoman
curl "https://photon.mailwoman.post/api?q=berlin&limit=3"
```

Consultez le [guide de première analyse](https://mailwoman.post/start), la [référence de la bibliothèque](https://mailwoman.post/reference/library) et les [langues et pays pris en charge](https://mailwoman.post/reference/support) pour les détails d'utilisation et les limites de couverture.

## Ce que fournit Mailwoman

- **Analyse et formatage d'adresses :** Étiquetage de séquences BIO calibré sur les composants postaux (`house_number`, `street`, `locality`, `region`, `postcode`, `country` et balises d'unité/lieu), associé aux gabarits de formatage par pays dans `@mailwoman/codex`.
- **Géocodage local avec provenance :** Résolution sur des couches SQLite scellées couvrant limites administratives, codes postaux, rues et registres nationaux d'adresses, renvoyant l'attribution des sources et le statut épistémique en plus des coordonnées.
- **Serveurs HTTP natifs et compatibles (drop-in) :** API HTTP native sans préfixe (`@mailwoman/api`) prenant en charge OGC API Common, Features, Search et DGGS Part 1 sur le port `9895`, ainsi que des serveurs drop-in compatibles au niveau du protocole pour [Nominatim](https://github.com/sister-software/mailwoman/tree/main/packages/nominatim) (`/search`, `/reverse`, `/status`), [Photon](https://github.com/sister-software/mailwoman/tree/main/packages/photon) (`/api`, `/reverse`) et [libpostal](https://github.com/sister-software/mailwoman/tree/main/packages/libpostal) (`/parse`, `/expand`), avec annotations de style OpenCage (`@mailwoman/annotations`).
- **Appariement d'enregistrements et résolution d'entités :** Blocage fondé sur le géocodage, score Fellegi-Sunter et clés primaires d'adresses stables (`@mailwoman/match`, `@mailwoman/entity-resolution`, `@mailwoman/address-id`).
- **Points d'intérêt et outils MCP :** Recherche de lieux et agrégations spatiales sur des couches Overture Places scellées, exposés aux agents d'IA via stdio par [`@mailwoman/mcp`](https://github.com/sister-software/mailwoman/tree/main/packages/mcp).

## Structure des dépôts

Le code et les données de Mailwoman sont répartis entre deux organisations GitHub avec une séparation claire entre le monorepo principal et les dépôts externes.

### Monorepo principal (`sister-software/mailwoman`)

[`github.com/sister-software/mailwoman`](https://github.com/sister-software/mailwoman) est un monorepo Yarn 4 comprenant 95 espaces de travail (73 paquets npm publiés sous `mailwoman`, `@mailwoman/*` et `create-mailwoman`) ainsi que des crates Cargo Rust pour l'entraînement, la tokenisation, la génération de tuiles vectorielles et l'inférence WebAssembly.

| Domaine | Paquets et crates représentatifs | Rôle |
| --- | --- | --- |
| Point d'entrée et pipeline | `mailwoman`, `@mailwoman/normalize`, `@mailwoman/locale-hint`, `@mailwoman/kind-classifier`, `@mailwoman/phrase-grouper` | CLI, pipeline de haut niveau, prétraitement déterministe et classification des requêtes |
| Moteur neuronal et poids | `@mailwoman/neural`, `@mailwoman/mtf`, `@mailwoman/neural-weights-*`, `packages/trainer` | Inférence Rust et ONNX, noyau WebAssembly SIMD, poids byte-stem et surcouches linguistiques |
| Gazetteer et couches spatiales | `@mailwoman/gazetteer`, `@mailwoman/resolver`, `@mailwoman/resolver-wof-sqlite`, `@mailwoman/postcode`, `@mailwoman/sqlite` | Constructeurs Who's On First, résolveurs SQLite, index binaires de codes postaux et manifestes de provenance |
| API natives, drop-ins et outils pour agents | `@mailwoman/api`, `@mailwoman/nominatim`, `@mailwoman/photon`, `@mailwoman/libpostal`, `@mailwoman/mcp` | Serveur HTTP et OGC API natif, adaptateurs de géocodage drop-in, annotations de style OpenCage et serveur MCP |
| Appariement et données de référence | `@mailwoman/codex`, `@mailwoman/match`, `@mailwoman/entity-resolution`, `@mailwoman/address-id`, `@mailwoman/evidence` | Gabarits d'adresses par pays, résolution d'entités guidée par géocodage et primitives de preuve typées |
| Interface et fonds de carte | `@mailwoman/react`, `@mailwoman/map-tui`, `packages/earth`, `packages/hrt` | Composants React, moteur de cartes braille en terminal, PWA Earth et Hilbert Rust Tiler |

Consultez le [catalogue des espaces de travail](https://github.com/sister-software/mailwoman/blob/main/docs/engineering/reference/workspaces.mdx) pour la liste complète des paquets et crates du monorepo.

### Cette organisation (`github.com/mailwoman`)

Les dépôts vivant hors du monorepo — intégrations bureautiques autonomes, forks épinglés de données ouvertes et miroirs géospatiaux amont — sont maintenus ici :

| Dépôt ou groupe | Nombre | Objet |
| --- | --- | --- |
| [`mailwoman/qgis`](https://github.com/mailwoman/qgis) | 1 | Extension QGIS 3.34+ / 4.x avec algorithmes Processing, panneau Search & Inspect, filtre Locator et serveur local géré |
| [`mailwoman/pg_mailwoman`](https://github.com/mailwoman/pg_mailwoman) | 1 | Extension PostgreSQL / PostGIS (`pgrx`) et worker de géocodage compagnon |
| [`mailwoman/duckdb-mailwoman`](https://github.com/mailwoman/duckdb-mailwoman) | 1 | Extension DuckDB pour l'analyse et la normalisation d'adresses directement en SQL |
| [`mailwoman/python-starter`](https://github.com/mailwoman/python-starter), [`mailwoman/rust-starter`](https://github.com/mailwoman/rust-starter) | 2 | Modèles de démarrage Copier et `cargo-generate` utilisant `mailwoman-client` |
| [`mailwoman/register-validate-action`](https://github.com/mailwoman/register-validate-action) | 1 | GitHub Action pour la validation hors ligne de registres d'adresses ISO 19160-3 en CI |
| `mailwoman/whosonfirst-data-admin-*` | 261 | Forks épinglés des dépôts de lieux administratifs Who's On First utilisés par `mailwoman gazetteer build admin` |
| `mailwoman/whosonfirst-data-postalcode-*` | 213 | Forks épinglés des dépôts de codes postaux Who's On First utilisés pour bâtir les couches postales |
| `mailwoman/whosonfirst-{sources,properties,placetypes,outcomes,data-deprecated}` | 5 | Dépôts de métadonnées Who's On First (taxonomie, propriétés, sources et dépréciations) |
| [`mailwoman/openaddresses`](https://github.com/mailwoman/openaddresses) | 1 | Fork des définitions de sources OpenAddresses pour l'ingestion des registres nationaux d'adresses |
| [`mailwoman/basemaps`](https://github.com/mailwoman/basemaps) | 1 | Fork de Protomaps Basemaps utilisé pour les styles de fonds de carte Earth et les builds PMTiles |
| [`mailwoman/taginfo-projects`](https://github.com/mailwoman/taginfo-projects), [`mailwoman/awesome-openstreetmap`](https://github.com/mailwoman/awesome-openstreetmap) | 2 | Forks des registres de l'écosystème OpenStreetMap |

Lorsque les manifestes de gazetteer ou les réponses OGC API de Mailwoman incluent un lien `via` vers `https://github.com/mailwoman`, ce lien désigne les forks Who's On First épinglés hébergés ici.

## Où trouver Mailwoman ailleurs

- **Site web et documentation :** [mailwoman.post](https://mailwoman.post)
- **Géocodeur navigateur (Earth) :** [earth.mailwoman.post](https://earth.mailwoman.post)
- **Paquets npm :** [`mailwoman`](https://www.npmjs.com/package/mailwoman) et [`@mailwoman/*`](https://www.npmjs.com/org/mailwoman)
- **Poids pré-entraînés, jeux de données et démo Space :** [huggingface.co/sister-software](https://huggingface.co/sister-software)
- **Miroir de code source dans l'UE :** [gitlab.opencode.de/sister-software/mailwoman](https://gitlab.opencode.de/sister-software/mailwoman)
- **Catalogues et références :** [Interoperable Europe OSS Catalogue](https://interoperable-europe.ec.europa.eu/eu-oss-catalogue/solutions/mailwoman) · [OpenStreetMap Wiki](https://wiki.openstreetmap.org/wiki/Mailwoman)

## Licence et éditeur

Mailwoman est développé et maintenu par **Nirrius, LLC, exerçant sous le nom de [Sister Software](https://sister.software)**.

Le logiciel est proposé sous double licence : **[AGPL-3.0-only](https://www.gnu.org/licenses/AGPL-3.0.html)** pour un usage open source et une **licence commerciale** pour les déploiements propriétaires ou à code source fermé. Contactez [hello@sister.software](mailto:hello@sister.software) pour toute demande de licence commerciale ou d'ingénierie.
