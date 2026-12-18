<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-1d40bc?style=flat-square" alt="Español"></a>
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

<p align="center"><strong>Un analizador de direcciones postales calibrado y aumentado por recuperación, geocodificador y conjunto de herramientas espaciales.</strong></p>

<p align="center">
  <a href="https://www.npmjs.com/package/mailwoman"><img alt="npm version" src="https://img.shields.io/npm/v/mailwoman?color=ff00b0&label=npm"></a>
  <a href="https://github.com/sister-software/mailwoman/actions/workflows/test.yml"><img alt="Tests" src="https://img.shields.io/github/actions/workflow/status/sister-software/mailwoman/test.yml?branch=main&label=tests"></a>
  <a href="https://www.bestpractices.dev/projects/13577"><img alt="OpenSSF Best Practices" src="https://www.bestpractices.dev/projects/13577/badge"></a>
  <img alt="license" src="https://img.shields.io/npm/l/mailwoman?color=663399">
  <img alt="node version" src="https://img.shields.io/node/v/mailwoman?color=339933">
</p>

<p align="center">
  <a href="https://github.com/sister-software/mailwoman"><strong>Repositorio principal</strong></a> ·
  <a href="https://earth.mailwoman.post">Demo en vivo (Earth)</a> ·
  <a href="https://mailwoman.post">Documentación</a> ·
  <a href="https://mailwoman.post/start">Primeros pasos</a> ·
  <a href="https://huggingface.co/sister-software">Hugging Face</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/sister-software/mailwoman/main/docs/static/img/readme-terminal.svg" alt="Sesión de terminal mostrando npx mailwoman parse convirtiendo una dirección en texto libre en componentes JSON estructurados" width="760">
</p>

> [!NOTE]
> **¿Buscas el código fuente principal?** El monorrepositorio principal de Mailwoman se encuentra en [`sister-software/mailwoman`](https://github.com/sister-software/mailwoman), mantenido por [Sister Software](https://github.com/sister-software). Esta organización `mailwoman` aloja integraciones independientes, herramientas satélite y los forks de datos abiertos que leen las compilaciones de diccionarios geográficos (gazetteers) y mapas base de Mailwoman.

Mailwoman convierte direcciones postales en texto libre en componentes etiquetados y los resuelve en coordenadas WGS-84 frente a diccionarios geográficos SQLite con trazabilidad de procedencia. Un pequeño etiquetador de secuencias neuronal no generativo se encarga de la gramática de direcciones, mientras que la evidencia geográfica y postal llega al modelo como características de entrada suaves en lugar de reemplazos rígidos. El mismo entorno de ejecución funciona dentro de tu propio proceso en Node.js (ONNX Runtime) y en el navegador (WebGPU o Rust `wasm32-simd128`), sin Elasticsearch, PostgreSQL ni una instalación de libpostal de varios gigabytes.

## Pruébalo

```sh
npx mailwoman parse "1600 Amphitheatre Parkway, Mountain View, CA 94043"
```

Instala la CLI, el entorno de ejecución neuronal y los pesos base como paquete de npm, o consulta directamente el endpoint alojado compatible con Photon:

```sh
npm install mailwoman
curl "https://photon.mailwoman.post/api?q=berlin&limit=3"
```

Consulta la [guía del primer análisis](https://mailwoman.post/start), la [referencia de la biblioteca](https://mailwoman.post/reference/library) y los [idiomas y países compatibles](https://mailwoman.post/reference/support) para conocer los detalles de uso y el alcance de cobertura.

## Qué ofrece Mailwoman

- **Análisis y formateo de direcciones:** Etiquetado de secuencias BIO calibrado sobre componentes postales (`house_number`, `street`, `locality`, `region`, `postcode`, `country` y etiquetas de unidad/lugar), combinado con formatos de dirección por país en `@mailwoman/codex`.
- **Geocodificación local con procedencia:** Resolución contra capas SQLite selladas para límites administrativos, códigos postales, calles y registros nacionales de direcciones, devolviendo atribución de fuentes y estado epistémico junto con las coordenadas.
- **Servidores HTTP nativos y compatibles (drop-in):** API HTTP nativa sin prefijo (`@mailwoman/api`) con OGC API Common, Features, Search y DGGS Part 1 en el puerto `9895`, además de servidores drop-in compatibles a nivel de protocolo para [Nominatim](https://github.com/sister-software/mailwoman/tree/main/packages/nominatim) (`/search`, `/reverse`, `/status`), [Photon](https://github.com/sister-software/mailwoman/tree/main/packages/photon) (`/api`, `/reverse`) y [libpostal](https://github.com/sister-software/mailwoman/tree/main/packages/libpostal) (`/parse`, `/expand`), con anotaciones al estilo OpenCage (`@mailwoman/annotations`).
- **Emparejamiento de registros y resolución de entidades:** Bloqueo basado en geocodificación, puntuación Fellegi-Sunter y claves primarias de dirección estables (`@mailwoman/match`, `@mailwoman/entity-resolution`, `@mailwoman/address-id`).
- **Puntos de interés y herramientas MCP:** Búsqueda de lugares y resúmenes espaciales sobre capas selladas de Overture Places, expuestos a agentes de IA por stdio mediante [`@mailwoman/mcp`](https://github.com/sister-software/mailwoman/tree/main/packages/mcp).

## Estructura del repositorio

El código y los datos de Mailwoman abarcan dos organizaciones de GitHub con un límite claro entre el monorrepositorio principal y los repositorios externos.

### Monorrepositorio principal (`sister-software/mailwoman`)

[`github.com/sister-software/mailwoman`](https://github.com/sister-software/mailwoman) es un monorrepositorio Yarn 4 con 95 workspaces (73 paquetes npm publicados bajo `mailwoman`, `@mailwoman/*` y `create-mailwoman`) además de crates Cargo de Rust para entrenamiento, tokenización, generación de teselas vectoriales e inferencia en WebAssembly.

| Área | Paquetes y crates representativos | Función |
| --- | --- | --- |
| Punto de entrada y pipeline | `mailwoman`, `@mailwoman/normalize`, `@mailwoman/locale-hint`, `@mailwoman/kind-classifier`, `@mailwoman/phrase-grouper` | CLI, pipeline de alto nivel, preprocesamiento determinista y clasificación de consultas |
| Entorno neuronal y pesos | `@mailwoman/neural`, `@mailwoman/mtf`, `@mailwoman/neural-weights-*`, `packages/trainer` | Inferencia en Rust y ONNX, kernel SIMD en WebAssembly, pesos byte-stem y capas de idioma |
| Diccionario geográfico y capas espaciales | `@mailwoman/gazetteer`, `@mailwoman/resolver`, `@mailwoman/resolver-wof-sqlite`, `@mailwoman/postcode`, `@mailwoman/sqlite` | Generadores de Who's On First, resolutores SQLite, índices binarios de códigos postales y manifiestos de procedencia |
| APIs nativas, drop-ins y herramientas para agentes | `@mailwoman/api`, `@mailwoman/nominatim`, `@mailwoman/photon`, `@mailwoman/libpostal`, `@mailwoman/mcp` | Servidor HTTP y OGC API nativo, adaptadores geocodificadores drop-in, anotaciones estilo OpenCage y servidor MCP |
| Emparejamiento de registros y datos de referencia | `@mailwoman/codex`, `@mailwoman/match`, `@mailwoman/entity-resolution`, `@mailwoman/address-id`, `@mailwoman/evidence` | Formatos de dirección por país, resolución de entidades guiada por geocodificación y primitivas de evidencia tipadas |
| Interfaz y mapas base | `@mailwoman/react`, `@mailwoman/map-tui`, `packages/earth`, `packages/hrt` | Componentes React, renderizador de mapas en braille para terminal, PWA Earth y Hilbert Rust Tiler |

Consulta el [catálogo de workspaces](https://github.com/sister-software/mailwoman/blob/main/docs/engineering/reference/workspaces.mdx) para ver cada paquete y crate del monorrepositorio.

### Esta organización (`github.com/mailwoman`)

Los repositorios que viven fuera del monorrepositorio —integraciones de escritorio independientes, forks fijados de datos abiertos y réplicas geoespaciales upstream— se mantienen aquí:

| Repositorio o grupo | Cantidad | Propósito |
| --- | --- | --- |
| [`mailwoman/qgis`](https://github.com/mailwoman/qgis) | 1 | Complemento para QGIS 3.34+ / 4.x con algoritmos de Processing, panel Search & Inspect, filtro Locator y servidor local gestionado |
| [`mailwoman/pg_mailwoman`](https://github.com/mailwoman/pg_mailwoman) | 1 | Extensión para PostgreSQL / PostGIS (`pgrx`) y worker complementario de geocodificación |
| [`mailwoman/duckdb-mailwoman`](https://github.com/mailwoman/duckdb-mailwoman) | 1 | Extensión de DuckDB para analizar y normalizar direcciones directamente en SQL |
| [`mailwoman/python-starter`](https://github.com/mailwoman/python-starter), [`mailwoman/rust-starter`](https://github.com/mailwoman/rust-starter) | 2 | Plantillas iniciales de Copier y `cargo-generate` que usan `mailwoman-client` |
| [`mailwoman/register-validate-action`](https://github.com/mailwoman/register-validate-action) | 1 | GitHub Action para validación sin conexión de registros de direcciones ISO 19160-3 en CI |
| `mailwoman/whosonfirst-data-admin-*` | 261 | Forks fijados de repositorios de lugares administrativos de Who's On First usados por `mailwoman gazetteer build admin` |
| `mailwoman/whosonfirst-data-postalcode-*` | 213 | Forks fijados de repositorios de códigos postales de Who's On First usados para construir capas de códigos postales |
| `mailwoman/whosonfirst-{sources,properties,placetypes,outcomes,data-deprecated}` | 5 | Repositorios de metadatos de taxonomía, propiedades, fuentes y obsolescencia de Who's On First |
| [`mailwoman/openaddresses`](https://github.com/mailwoman/openaddresses) | 1 | Fork de definiciones de fuentes de OpenAddresses para la ingesta de registros nacionales de direcciones |
| [`mailwoman/basemaps`](https://github.com/mailwoman/basemaps) | 1 | Fork de Protomaps Basemaps usado para estilos de mapas base de Earth y compilaciones de PMTiles |
| [`mailwoman/taginfo-projects`](https://github.com/mailwoman/taginfo-projects), [`mailwoman/awesome-openstreetmap`](https://github.com/mailwoman/awesome-openstreetmap) | 2 | Forks de registros del ecosistema OpenStreetMap |

Cuando los manifiestos de gazetteer o las respuestas de la API OGC de Mailwoman incluyen un enlace `via` hacia `https://github.com/mailwoman`, dicho enlace identifica los forks fijados de Who's On First alojados aquí.

## Dónde más está Mailwoman

- **Sitio web y documentación:** [mailwoman.post](https://mailwoman.post)
- **Geocodificador en navegador (Earth):** [earth.mailwoman.post](https://earth.mailwoman.post)
- **Paquetes npm:** [`mailwoman`](https://www.npmjs.com/package/mailwoman) y [`@mailwoman/*`](https://www.npmjs.com/org/mailwoman)
- **Pesos preentrenados, conjuntos de datos y demo en Space:** [huggingface.co/sister-software](https://huggingface.co/sister-software)
- **Réplica de código fuente en la UE:** [gitlab.opencode.de/sister-software/mailwoman](https://gitlab.opencode.de/sister-software/mailwoman)
- **Catálogos y referencias:** [Interoperable Europe OSS Catalogue](https://interoperable-europe.ec.europa.eu/eu-oss-catalogue/solutions/mailwoman) · [OpenStreetMap Wiki](https://wiki.openstreetmap.org/wiki/Mailwoman)

## Licencia y editor

Mailwoman es desarrollado y mantenido por **Nirrius, LLC, operando comercialmente como [Sister Software](https://sister.software)**.

El software tiene licencia dual bajo **[AGPL-3.0-only](https://www.gnu.org/licenses/AGPL-3.0.html)** para uso de código abierto y una **licencia comercial** para despliegues de código cerrado o propietarios. Contacta con [hello@sister.software](mailto:hello@sister.software) para consultas de licenciamiento comercial o ingeniería.
