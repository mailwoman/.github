<p align="center">
  <a href="https://github.com/mailwoman/.github/blob/main/profile/README.md"><img src="https://img.shields.io/badge/lang-English-1d40bc?style=flat-square" alt="English"></a>
  <a href="https://github.com/mailwoman/.github/blob/main/profile/README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="https://github.com/mailwoman/.github/blob/main/profile/README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="https://github.com/mailwoman/.github/blob/main/profile/README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="https://github.com/mailwoman/.github/blob/main/profile/README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="https://github.com/mailwoman/.github/blob/main/profile/README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="https://github.com/mailwoman/.github/blob/main/profile/README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-334155?style=flat-square" alt="العربية"></a>
  <a href="https://github.com/mailwoman/.github/blob/main/profile/README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="https://github.com/mailwoman/.github/blob/main/profile/README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="繁體中文"></a>
  <a href="https://github.com/mailwoman/.github/blob/main/profile/README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-334155?style=flat-square" alt="日本語"></a>
  <a href="https://github.com/mailwoman/.github/blob/main/profile/README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sister-software/mailwoman/main/docs/static/img/mailwoman-seal-magenta.svg">
    <img src="https://raw.githubusercontent.com/sister-software/mailwoman/main/docs/static/img/mailwoman-seal-navy.svg" alt="Mailwoman seal" width="88" height="88">
  </picture>
</p>

<h1 align="center">Mailwoman</h1>

<p align="center"><strong>A calibrated, retrieval-augmented postal-address parser, geocoder, and spatial toolkit.</strong></p>

<p align="center">
  <a href="https://www.npmjs.com/package/mailwoman"><img alt="npm version" src="https://img.shields.io/npm/v/mailwoman?color=ff00b0&label=npm"></a>
  <a href="https://github.com/sister-software/mailwoman/actions/workflows/test.yml"><img alt="Tests" src="https://img.shields.io/github/actions/workflow/status/sister-software/mailwoman/test.yml?branch=main&label=tests"></a>
  <a href="https://www.bestpractices.dev/projects/13577"><img alt="OpenSSF Best Practices" src="https://www.bestpractices.dev/projects/13577/badge"></a>
  <img alt="license" src="https://img.shields.io/npm/l/mailwoman?color=663399">
  <img alt="node version" src="https://img.shields.io/node/v/mailwoman?color=339933">
</p>

<p align="center">
  <a href="https://github.com/sister-software/mailwoman"><strong>Main repository</strong></a> ·
  <a href="https://earth.mailwoman.post">Live demo (Earth)</a> ·
  <a href="https://mailwoman.post">Docs</a> ·
  <a href="https://mailwoman.post/start">Getting started</a> ·
  <a href="https://huggingface.co/sister-software">Hugging Face</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/sister-software/mailwoman/main/docs/static/img/readme-terminal.svg" alt="Terminal session showing npx mailwoman parse turning a free-text address into structured JSON components" width="760">
</p>

> [!NOTE]
> **Looking for the core source code?** The main Mailwoman monorepo lives at [`sister-software/mailwoman`](https://github.com/sister-software/mailwoman), maintained by [Sister Software](https://github.com/sister-software). This `mailwoman` organization hosts standalone integrations, satellite tooling, and the open-data forks that Mailwoman's gazetteer and basemap builds read.

Mailwoman turns free-text postal addresses into labeled components and resolves them to WGS-84 coordinates against provenance-tracked SQLite gazetteers. A small, non-generative neural sequence labeler handles address grammar while gazetteer and postal evidence reach the model as soft input features rather than hard overrides. The same runtime operates inside your own process in Node.js (ONNX Runtime) and the browser (WebGPU or Rust `wasm32-simd128`), without Elasticsearch, PostgreSQL, or a multi-gigabyte libpostal installation.

## Try it

```sh
npx mailwoman parse "1600 Amphitheatre Parkway, Mountain View, CA 94043"
```

Install the CLI, neural runtime, and base weights as an npm package, or query the hosted Photon-compatible endpoint directly:

```sh
npm install mailwoman
curl "https://photon.mailwoman.post/api?q=berlin&limit=3"
```

See the [first parse walkthrough](https://mailwoman.post/start), the [library reference](https://mailwoman.post/reference/library), and the [supported languages and countries](https://mailwoman.post/reference/support) for usage details and coverage bounds.

## What Mailwoman provides

- **Address parsing and formatting:** Calibrated BIO sequence labeling over postal components (`house_number`, `street`, `locality`, `region`, `postcode`, `country`, and unit/venue tags), paired with per-country formatting layouts in `@mailwoman/codex`.
- **Local geocoding with provenance:** Resolution against sealed SQLite layers for administrative boundaries, postcodes, streets, and national address registers, returning source attribution and epistemic status alongside coordinates.
- **Native and drop-in HTTP servers:** Unprefixed native HTTP API (`@mailwoman/api`) with OGC API Common, Features, Search, and DGGS Part 1 on port `9895`, plus wire-compatible drop-in servers for [Nominatim](https://github.com/sister-software/mailwoman/tree/main/packages/nominatim) (`/search`, `/reverse`, `/status`), [Photon](https://github.com/sister-software/mailwoman/tree/main/packages/photon) (`/api`, `/reverse`), and [libpostal](https://github.com/sister-software/mailwoman/tree/main/packages/libpostal) (`/parse`, `/expand`), with OpenCage-style annotations (`@mailwoman/annotations`).
- **Record matching and entity resolution:** Geocode-first blocking, Fellegi-Sunter scoring, and stable address primary keys (`@mailwoman/match`, `@mailwoman/entity-resolution`, `@mailwoman/address-id`).
- **Points of interest and MCP tools:** Venue search and spatial rollups over sealed Overture Places layers, exposed to AI agents over stdio through [`@mailwoman/mcp`](https://github.com/sister-software/mailwoman/tree/main/packages/mcp).

## Repository structure

Mailwoman's code and data span two GitHub organizations with a clear boundary between the core monorepo and external repositories.

### Core monorepo (`sister-software/mailwoman`)

[`github.com/sister-software/mailwoman`](https://github.com/sister-software/mailwoman) is a Yarn 4 monorepo containing 95 workspaces (73 published npm packages under `mailwoman`, `@mailwoman/*`, and `create-mailwoman`) plus Rust cargo crates for training, tokenization, vector tiling, and WebAssembly inference.

| Area | Representative packages and crates | Role |
| --- | --- | --- |
| Entry point and pipeline | `mailwoman`, `@mailwoman/normalize`, `@mailwoman/locale-hint`, `@mailwoman/kind-classifier`, `@mailwoman/phrase-grouper` | CLI, high-level pipeline, deterministic preprocessing, and query classification |
| Neural runtime and weights | `@mailwoman/neural`, `@mailwoman/mtf`, `@mailwoman/neural-weights-*`, `packages/trainer` | Rust and ONNX inference, WebAssembly SIMD kernel, byte-stem weights, and locale overlays |
| Gazetteer and spatial layers | `@mailwoman/gazetteer`, `@mailwoman/resolver`, `@mailwoman/resolver-wof-sqlite`, `@mailwoman/postcode`, `@mailwoman/sqlite` | Who's On First builders, SQLite resolvers, binary postcode indexes, and provenance manifests |
| Native APIs, drop-ins, and agent tools | `@mailwoman/api`, `@mailwoman/nominatim`, `@mailwoman/photon`, `@mailwoman/libpostal`, `@mailwoman/mcp` | Native HTTP and OGC API server, drop-in geocoder adapters, OpenCage-style annotations, and MCP server |
| Record matching and reference data | `@mailwoman/codex`, `@mailwoman/match`, `@mailwoman/entity-resolution`, `@mailwoman/address-id`, `@mailwoman/evidence` | Country address layouts, geocode-first entity resolution, and typed evidence primitives |
| UI and basemaps | `@mailwoman/react`, `@mailwoman/map-tui`, `packages/earth`, `packages/hrt` | React components, terminal braille map renderer, Earth PWA, and Hilbert Rust Tiler |

Read the [workspace catalog](https://github.com/sister-software/mailwoman/blob/main/docs/engineering/reference/workspaces.mdx) for every package and crate in the monorepo.

### This organization (`github.com/mailwoman`)

Repositories that live outside the monorepo—standalone desktop integrations, pinned open-data forks, and upstream geospatial mirrors—are maintained here:

| Repository or group | Count | Purpose |
| --- | --- | --- |
| [`mailwoman/qgis`](https://github.com/mailwoman/qgis) | 1 | QGIS 3.34+ / 4.x plugin with Processing algorithms, Search & Inspect dock, Locator filter, and managed local server |
| [`mailwoman/pg_mailwoman`](https://github.com/mailwoman/pg_mailwoman) | 1 | PostgreSQL / PostGIS extension (`pgrx`) and companion geocoding worker |
| [`mailwoman/duckdb-mailwoman`](https://github.com/mailwoman/duckdb-mailwoman) | 1 | DuckDB extension for in-SQL address parsing and normalization |
| [`mailwoman/python-starter`](https://github.com/mailwoman/python-starter), [`mailwoman/rust-starter`](https://github.com/mailwoman/rust-starter) | 2 | Copier and `cargo-generate` starter templates using `mailwoman-client` |
| [`mailwoman/register-validate-action`](https://github.com/mailwoman/register-validate-action) | 1 | GitHub Action for offline ISO 19160-3 address register validation in CI |
| `mailwoman/whosonfirst-data-admin-*` | 261 | Pinned forks of Who's On First administrative place repositories used by `mailwoman gazetteer build admin` |
| `mailwoman/whosonfirst-data-postalcode-*` | 213 | Pinned forks of Who's On First postal-code repositories used to construct postcode layers |
| `mailwoman/whosonfirst-{sources,properties,placetypes,outcomes,data-deprecated}` | 5 | Who's On First taxonomy, property, source, and deprecation metadata repositories |
| [`mailwoman/openaddresses`](https://github.com/mailwoman/openaddresses) | 1 | Fork of OpenAddresses source definitions for national address-register ingestion |
| [`mailwoman/basemaps`](https://github.com/mailwoman/basemaps) | 1 | Fork of Protomaps Basemaps used for Earth basemap styles and PMTiles builds |
| [`mailwoman/taginfo-projects`](https://github.com/mailwoman/taginfo-projects), [`mailwoman/awesome-openstreetmap`](https://github.com/mailwoman/awesome-openstreetmap) | 2 | OpenStreetMap ecosystem registry forks |

When Mailwoman's gazetteer manifests or OGC API responses include a `via` link to `https://github.com/mailwoman`, that link identifies the pinned Who's On First forks hosted here.

## Where else Mailwoman lives

- **Website and documentation:** [mailwoman.post](https://mailwoman.post)
- **Browser geocoder (Earth):** [earth.mailwoman.post](https://earth.mailwoman.post)
- **npm packages:** [`mailwoman`](https://www.npmjs.com/package/mailwoman) and [`@mailwoman/*`](https://www.npmjs.com/org/mailwoman)
- **Pretrained weights, datasets, and Space demo:** [huggingface.co/sister-software](https://huggingface.co/sister-software)
- **EU source mirror:** [gitlab.opencode.de/sister-software/mailwoman](https://gitlab.opencode.de/sister-software/mailwoman)
- **Catalogs and references:** [Interoperable Europe OSS Catalogue](https://interoperable-europe.ec.europa.eu/eu-oss-catalogue/solutions/mailwoman) · [OpenStreetMap Wiki](https://wiki.openstreetmap.org/wiki/Mailwoman)

## License and publisher

Mailwoman is developed and maintained by **Nirrius, LLC, doing business as [Sister Software](https://sister.software)**.

The software is dual-licensed under **[AGPL-3.0-only](https://www.gnu.org/licenses/AGPL-3.0.html)** for open-source use and a **commercial license** for closed-source or proprietary deployments. Contact [hello@sister.software](mailto:hello@sister.software) for commercial licensing or engineering inquiries.
