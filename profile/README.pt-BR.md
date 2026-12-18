<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-1d40bc?style=flat-square" alt="Português (Brasil)"></a>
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

<p align="center"><strong>Um analisador de endereços postais calibrado e aumentado por recuperação, geocodificador e kit de ferramentas espaciais.</strong></p>

<p align="center">
  <a href="https://www.npmjs.com/package/mailwoman"><img alt="npm version" src="https://img.shields.io/npm/v/mailwoman?color=ff00b0&label=npm"></a>
  <a href="https://github.com/sister-software/mailwoman/actions/workflows/test.yml"><img alt="Tests" src="https://img.shields.io/github/actions/workflow/status/sister-software/mailwoman/test.yml?branch=main&label=tests"></a>
  <a href="https://www.bestpractices.dev/projects/13577"><img alt="OpenSSF Best Practices" src="https://www.bestpractices.dev/projects/13577/badge"></a>
  <img alt="license" src="https://img.shields.io/npm/l/mailwoman?color=663399">
  <img alt="node version" src="https://img.shields.io/node/v/mailwoman?color=339933">
</p>

<p align="center">
  <a href="https://github.com/sister-software/mailwoman"><strong>Repositório principal</strong></a> ·
  <a href="https://earth.mailwoman.post">Demo ao vivo (Earth)</a> ·
  <a href="https://mailwoman.post">Documentação</a> ·
  <a href="https://mailwoman.post/start">Primeiros passos</a> ·
  <a href="https://huggingface.co/sister-software">Hugging Face</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/sister-software/mailwoman/main/docs/static/img/readme-terminal.svg" alt="Sessão de terminal mostrando npx mailwoman parse transformando um endereço em texto livre em componentes JSON estruturados" width="760">
</p>

> [!NOTE]
> **Procurando o código-fonte principal?** O monorepositório principal do Mailwoman fica em [`sister-software/mailwoman`](https://github.com/sister-software/mailwoman), mantido pela [Sister Software](https://github.com/sister-software). Esta organização `mailwoman` hospeda integrações independentes, ferramentas satélite e os forks de dados abertos lidos pelos builds de gazetteers e mapas-base do Mailwoman.

O Mailwoman transforma endereços postais em texto livre em componentes rotulados e os resolve em coordenadas WGS-84 usando gazetteers SQLite com rastreamento de proveniência. Um pequeno rotulador neural de sequências, não generativo, cuida da gramática de endereços enquanto as evidências geográficas e postais chegam ao modelo como atributos de entrada suaves em vez de substituições rígidas. O mesmo runtime executa dentro do seu próprio processo no Node.js (ONNX Runtime) e no navegador (WebGPU ou Rust `wasm32-simd128`), sem Elasticsearch, PostgreSQL nem uma instalação do libpostal de vários gigabytes.

## Experimente

```sh
npx mailwoman parse "1600 Amphitheatre Parkway, Mountain View, CA 94043"
```

Instale a CLI, o runtime neural e os pesos base como pacote npm, ou consulte diretamente o endpoint hospedado compatível com o Photon:

```sh
npm install mailwoman
curl "https://photon.mailwoman.post/api?q=berlin&limit=3"
```

Consulte o [guia do primeiro parse](https://mailwoman.post/start), a [referência da biblioteca](https://mailwoman.post/reference/library) e os [idiomas e países suportados](https://mailwoman.post/reference/support) para detalhes de uso e limites de cobertura.

## O que o Mailwoman oferece

- **Análise e formatação de endereços:** Rotulação de sequências BIO calibrada para componentes postais (`house_number`, `street`, `locality`, `region`, `postcode`, `country` e tags de unidade/local), combinada com layouts de formatação por país em `@mailwoman/codex`.
- **Geocodificação local com proveniência:** Resolução sobre camadas SQLite seladas para limites administrativos, códigos postais, ruas e cadastros nacionais de endereços, retornando atribuição de fonte e status epistêmico junto com as coordenadas.
- **Servidores HTTP nativos e drop-in:** API HTTP nativa sem prefixo (`@mailwoman/api`) com OGC API Common, Features, Search e DGGS Part 1 na porta `9895`, além de servidores drop-in compatíveis em protocolo para [Nominatim](https://github.com/sister-software/mailwoman/tree/main/packages/nominatim) (`/search`, `/reverse`, `/status`), [Photon](https://github.com/sister-software/mailwoman/tree/main/packages/photon) (`/api`, `/reverse`) e [libpostal](https://github.com/sister-software/mailwoman/tree/main/packages/libpostal) (`/parse`, `/expand`), com anotações no estilo OpenCage (`@mailwoman/annotations`).
- **Correspondência de registros e resolução de entidades:** Bloqueio orientado por geocodificação, pontuação Fellegi-Sunter e chaves primárias de endereço estáveis (`@mailwoman/match`, `@mailwoman/entity-resolution`, `@mailwoman/address-id`).
- **Pontos de interesse e ferramentas MCP:** Busca de locais e agregações espaciais sobre camadas seladas do Overture Places, expostos a agentes de IA via stdio por meio de [`@mailwoman/mcp`](https://github.com/sister-software/mailwoman/tree/main/packages/mcp).

## Estrutura dos repositórios

O código e os dados do Mailwoman abrangem duas organizações do GitHub com uma fronteira clara entre o monorepositório principal e os repositórios externos.

### Monorepositório principal (`sister-software/mailwoman`)

[`github.com/sister-software/mailwoman`](https://github.com/sister-software/mailwoman) é um monorepositório Yarn 4 contendo 95 workspaces (73 pacotes npm publicados sob `mailwoman`, `@mailwoman/*` e `create-mailwoman`), além de crates Cargo em Rust para treinamento, tokenização, geração de tiles vetoriais e inferência em WebAssembly.

| Área | Pacotes e crates representativos | Papel |
| --- | --- | --- |
| Ponto de entrada e pipeline | `mailwoman`, `@mailwoman/normalize`, `@mailwoman/locale-hint`, `@mailwoman/kind-classifier`, `@mailwoman/phrase-grouper` | CLI, pipeline de alto nível, pré-processamento determinístico e classificação de consultas |
| Runtime neural e pesos | `@mailwoman/neural`, `@mailwoman/mtf`, `@mailwoman/neural-weights-*`, `packages/trainer` | Inferência em Rust e ONNX, kernel SIMD em WebAssembly, pesos byte-stem e overlays de idioma |
| Gazetteer e camadas espaciais | `@mailwoman/gazetteer`, `@mailwoman/resolver`, `@mailwoman/resolver-wof-sqlite`, `@mailwoman/postcode`, `@mailwoman/sqlite` | Builders do Who's On First, resolvedores SQLite, índices binários de códigos postais e manifestos de proveniência |
| APIs nativas, drop-ins e ferramentas para agentes | `@mailwoman/api`, `@mailwoman/nominatim`, `@mailwoman/photon`, `@mailwoman/libpostal`, `@mailwoman/mcp` | Servidor HTTP e OGC API nativo, adaptadores geocodificadores drop-in, anotações no estilo OpenCage e servidor MCP |
| Correspondência de registros e dados de referência | `@mailwoman/codex`, `@mailwoman/match`, `@mailwoman/entity-resolution`, `@mailwoman/address-id`, `@mailwoman/evidence` | Layouts de endereços por país, resolução de entidades baseada em geocodificação e primitivas tipadas de evidência |
| UI e mapas-base | `@mailwoman/react`, `@mailwoman/map-tui`, `packages/earth`, `packages/hrt` | Componentes React, renderizador de mapas em braille para terminal, PWA Earth e Hilbert Rust Tiler |

Leia o [catálogo de workspaces](https://github.com/sister-software/mailwoman/blob/main/docs/engineering/reference/workspaces.mdx) para ver cada pacote e crate do monorepositório.

### Esta organização (`github.com/mailwoman`)

Repositórios que vivem fora do monorepositório — integrações desktop independentes, forks fixados de dados abertos e espelhos geoespaciais upstream — são mantidos aqui:

| Repositório ou grupo | Quantidade | Finalidade |
| --- | --- | --- |
| [`mailwoman/qgis`](https://github.com/mailwoman/qgis) | 1 | Plugin para QGIS 3.34+ / 4.x com algoritmos de Processing, painel Search & Inspect, filtro Locator e servidor local gerenciado |
| [`mailwoman/pg_mailwoman`](https://github.com/mailwoman/pg_mailwoman) | 1 | Extensão para PostgreSQL / PostGIS (`pgrx`) e worker auxiliar de geocodificação |
| [`mailwoman/duckdb-mailwoman`](https://github.com/mailwoman/duckdb-mailwoman) | 1 | Extensão do DuckDB para análise e normalização de endereços diretamente em SQL |
| [`mailwoman/python-starter`](https://github.com/mailwoman/python-starter), [`mailwoman/rust-starter`](https://github.com/mailwoman/rust-starter) | 2 | Templates iniciais Copier e `cargo-generate` usando `mailwoman-client` |
| [`mailwoman/register-validate-action`](https://github.com/mailwoman/register-validate-action) | 1 | GitHub Action para validação offline de registros de endereços ISO 19160-3 em CI |
| `mailwoman/whosonfirst-data-admin-*` | 261 | Forks fixados de repositórios de localidades administrativas do Who's On First usados por `mailwoman gazetteer build admin` |
| `mailwoman/whosonfirst-data-postalcode-*` | 213 | Forks fixados de repositórios de códigos postais do Who's On First usados para construir camadas postais |
| `mailwoman/whosonfirst-{sources,properties,placetypes,outcomes,data-deprecated}` | 5 | Repositórios de metadados do Who's On First (taxonomia, propriedades, fontes e descontinuação) |
| [`mailwoman/openaddresses`](https://github.com/mailwoman/openaddresses) | 1 | Fork das definições de fontes do OpenAddresses para ingestão de cadastros nacionais de endereços |
| [`mailwoman/basemaps`](https://github.com/mailwoman/basemaps) | 1 | Fork do Protomaps Basemaps usado para estilos de mapas-base do Earth e builds de PMTiles |
| [`mailwoman/taginfo-projects`](https://github.com/mailwoman/taginfo-projects), [`mailwoman/awesome-openstreetmap`](https://github.com/mailwoman/awesome-openstreetmap) | 2 | Forks de diretórios do ecossistema OpenStreetMap |

Quando os manifestos de gazetteer ou respostas OGC API do Mailwoman incluem um link `via` para `https://github.com/mailwoman`, esse link identifica os forks fixados do Who's On First hospedados aqui.

## Onde mais o Mailwoman está

- **Site e documentação:** [mailwoman.post](https://mailwoman.post)
- **Geocodificador no navegador (Earth):** [earth.mailwoman.post](https://earth.mailwoman.post)
- **Pacotes npm:** [`mailwoman`](https://www.npmjs.com/package/mailwoman) e [`@mailwoman/*`](https://www.npmjs.com/org/mailwoman)
- **Pesos pré-treinados, conjuntos de dados e demo no Space:** [huggingface.co/sister-software](https://huggingface.co/sister-software)
- **Espelho de código-fonte na UE:** [gitlab.opencode.de/sister-software/mailwoman](https://gitlab.opencode.de/sister-software/mailwoman)
- **Catálogos e referências:** [Interoperable Europe OSS Catalogue](https://interoperable-europe.ec.europa.eu/eu-oss-catalogue/solutions/mailwoman) · [OpenStreetMap Wiki](https://wiki.openstreetmap.org/wiki/Mailwoman)

## Licença e publicador

O Mailwoman é desenvolvido e mantido pela **Nirrius, LLC, atuando comercialmente como [Sister Software](https://sister.software)**.

O software possui licenciamento duplo sob **[AGPL-3.0-only](https://www.gnu.org/licenses/AGPL-3.0.html)** para uso open-source e uma **licença comercial** para implantações proprietárias ou de código fechado. Entre em contato com [hello@sister.software](mailto:hello@sister.software) para consultas sobre licenciamento comercial ou engenharia.
