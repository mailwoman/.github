<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-334155?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-1d40bc?style=flat-square" alt="繁體中文"></a>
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

<p align="center"><strong>經過校準、檢索增強的郵政地址解析器、地理編碼器與空間工具套件。</strong></p>

<p align="center">
  <a href="https://www.npmjs.com/package/mailwoman"><img alt="npm version" src="https://img.shields.io/npm/v/mailwoman?color=ff00b0&label=npm"></a>
  <a href="https://github.com/sister-software/mailwoman/actions/workflows/test.yml"><img alt="Tests" src="https://img.shields.io/github/actions/workflow/status/sister-software/mailwoman/test.yml?branch=main&label=tests"></a>
  <a href="https://www.bestpractices.dev/projects/13577"><img alt="OpenSSF Best Practices" src="https://www.bestpractices.dev/projects/13577/badge"></a>
  <img alt="license" src="https://img.shields.io/npm/l/mailwoman?color=663399">
  <img alt="node version" src="https://img.shields.io/node/v/mailwoman?color=339933">
</p>

<p align="center">
  <a href="https://github.com/sister-software/mailwoman"><strong>主要儲存庫</strong></a> ·
  <a href="https://earth.mailwoman.post">線上展示（Earth）</a> ·
  <a href="https://mailwoman.post">文件</a> ·
  <a href="https://mailwoman.post/start">快速開始</a> ·
  <a href="https://huggingface.co/sister-software">Hugging Face</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/sister-software/mailwoman/main/docs/static/img/readme-terminal.svg" alt="終端機工作階段示範：npx mailwoman parse 將自由文字地址轉換為結構化 JSON 元件" width="760">
</p>

> [!NOTE]
> **正在尋找核心原始碼？** Mailwoman 的主要 monorepo 位於 [`sister-software/mailwoman`](https://github.com/sister-software/mailwoman)，由 [Sister Software](https://github.com/sister-software) 維護。此 `mailwoman` 組織託管獨立整合套件、周邊工具，以及供 Mailwoman 地名錄與底圖建置讀取的開放資料分支儲存庫。

Mailwoman 將自由文字郵政地址轉換為帶標籤的元件，並依據可追溯來源的 SQLite 地名錄解析為 WGS-84 座標。一個輕量級、非生成式的神經序列標註器負責處理地址文法，而地名錄與郵政證據則作為軟輸入特徵而非硬性覆寫提供給模型。同一個執行時期可直接於您的處理程序內運行在 Node.js（ONNX Runtime）與瀏覽器（WebGPU 或 Rust `wasm32-simd128`），無須 Elasticsearch、PostgreSQL 或數 GB 大小的 libpostal 安裝。

## 立即體驗

```sh
npx mailwoman parse "1600 Amphitheatre Parkway, Mountain View, CA 94043"
```

將 CLI、神經執行時期與基礎權重作為 npm 套件安裝，或直接查詢託管的 Photon 相容端點：

```sh
npm install mailwoman
curl "https://photon.mailwoman.post/api?q=berlin&limit=3"
```

請參閱[首次解析導覽](https://mailwoman.post/start)、[函式庫參考](https://mailwoman.post/reference/library)與[支援的語言與國家/地區](https://mailwoman.post/reference/support)，以了解使用細節與涵蓋範圍。

## Mailwoman 提供的功能

- **地址解析與格式化：** 對郵政元件（`house_number`、`street`、`locality`、`region`、`postcode`、`country` 及單位/場所標籤）進行經校準的 BIO 序列標註，並搭配 `@mailwoman/codex` 中各國家/地區的格式化版面。
- **具備來源追蹤的本機地理編碼：** 針對封裝的 SQLite 圖層解析行政區界、郵遞區號、街道與國家地址名錄，在回傳座標的同時提供資料來源歸屬與認知狀態。
- **原生與無縫替代 HTTP 伺服器：** 位於連接埠 `9895` 的無前綴原生 HTTP API（`@mailwoman/api`），支援 OGC API Common、Features、Search 與 DGGS Part 1，並提供協定相容的無縫替代伺服器，包括 [Nominatim](https://github.com/sister-software/mailwoman/tree/main/packages/nominatim)（`/search`、`/reverse`、`/status`）、[Photon](https://github.com/sister-software/mailwoman/tree/main/packages/photon)（`/api`、`/reverse`）與 [libpostal](https://github.com/sister-software/mailwoman/tree/main/packages/libpostal)（`/parse`、`/expand`），且內建 OpenCage 風格註記（`@mailwoman/annotations`）。
- **紀錄比對與實體解析：** 地理編碼優先分塊、Fellegi-Sunter 評分與穩定的地址主鍵（`@mailwoman/match`、`@mailwoman/entity-resolution`、`@mailwoman/address-id`）。
- **興趣點與 MCP 工具：** 針對封裝的 Overture Places 圖層提供場所搜尋與空間彙整，並透過 [`@mailwoman/mcp`](https://github.com/sister-software/mailwoman/tree/main/packages/mcp) 經由 stdio 提供給 AI 代理使用。

## 儲存庫架構

Mailwoman 的程式碼與資料橫跨兩個 GitHub 組織，在核心 monorepo 與外部儲存庫之間劃分明確界線。

### 核心 monorepo（`sister-software/mailwoman`）

[`github.com/sister-software/mailwoman`](https://github.com/sister-software/mailwoman) 是一個 Yarn 4 monorepo，包含 95 個工作區（於 `mailwoman`、`@mailwoman/*` 與 `create-mailwoman` 下發布 73 個 npm 套件）以及用於訓練、分詞、向量圖磚建置與 WebAssembly 推論的 Rust Cargo crate。

| 領域 | 代表性套件與 crate | 角色 |
| --- | --- | --- |
| 進入點與管線 | `mailwoman`, `@mailwoman/normalize`, `@mailwoman/locale-hint`, `@mailwoman/kind-classifier`, `@mailwoman/phrase-grouper` | CLI、高階管線、確定性前處理與查詢分類 |
| 神經執行時期與權重 | `@mailwoman/neural`, `@mailwoman/mtf`, `@mailwoman/neural-weights-*`, `packages/trainer` | Rust 與 ONNX 推論、WebAssembly SIMD 核心、byte-stem 權重與語系覆蓋層 |
| 地名錄與空間圖層 | `@mailwoman/gazetteer`, `@mailwoman/resolver`, `@mailwoman/resolver-wof-sqlite`, `@mailwoman/postcode`, `@mailwoman/sqlite` | Who's On First 建置工具、SQLite 解析器、二進位郵遞區號索引與來源清單 |
| 原生 API、替代伺服器與代理工具 | `@mailwoman/api`, `@mailwoman/nominatim`, `@mailwoman/photon`, `@mailwoman/libpostal`, `@mailwoman/mcp` | 原生 HTTP 與 OGC API 伺服器、無縫替代地理編碼轉接器、OpenCage 風格註記與 MCP 伺服器 |
| 紀錄比對與參考資料 | `@mailwoman/codex`, `@mailwoman/match`, `@mailwoman/entity-resolution`, `@mailwoman/address-id`, `@mailwoman/evidence` | 各國地址格式、地理編碼優先實體解析與具型別的證據原語 |
| 介面與底圖 | `@mailwoman/react`, `@mailwoman/map-tui`, `packages/earth`, `packages/hrt` | React 元件、終端機點字地圖算繪器、Earth PWA 與 Hilbert Rust Tiler |

請閱讀[工作區目錄](https://github.com/sister-software/mailwoman/blob/main/docs/engineering/reference/workspaces.mdx)以查看 monorepo 中的每個套件與 crate。

### 本組織（`github.com/mailwoman`）

位於 monorepo 之外的儲存庫——獨立桌面整合、鎖定版本的開放資料分支與上游地理空間鏡像——維護於此：

| 儲存庫或群組 | 數量 | 用途 |
| --- | --- | --- |
| [`mailwoman/qgis`](https://github.com/mailwoman/qgis) | 1 | QGIS 3.34+ / 4.x 外掛，提供 Processing 演算法、Search & Inspect 面板、Locator 篩選器與受管本機伺服器 |
| [`mailwoman/pg_mailwoman`](https://github.com/mailwoman/pg_mailwoman) | 1 | PostgreSQL / PostGIS 擴充功能（`pgrx`）與配套地理編碼 worker |
| [`mailwoman/duckdb-mailwoman`](https://github.com/mailwoman/duckdb-mailwoman) | 1 | DuckDB 擴充功能，支援在 SQL 中直接解析與正規化地址 |
| [`mailwoman/python-starter`](https://github.com/mailwoman/python-starter), [`mailwoman/rust-starter`](https://github.com/mailwoman/rust-starter) | 2 | 使用 `mailwoman-client` 的 Copier 與 `cargo-generate` 起始範本 |
| [`mailwoman/register-validate-action`](https://github.com/mailwoman/register-validate-action) | 1 | 用於在 CI 中離線驗證 ISO 19160-3 地址名錄的 GitHub Action |
| `mailwoman/whosonfirst-data-admin-*` | 261 | 供 `mailwoman gazetteer build admin` 使用的 Who's On First 行政區地名儲存庫鎖定分支 |
| `mailwoman/whosonfirst-data-postalcode-*` | 213 | 用於建置郵遞區號圖層的 Who's On First 郵遞區號儲存庫鎖定分支 |
| `mailwoman/whosonfirst-{sources,properties,placetypes,outcomes,data-deprecated}` | 5 | Who's On First 分類法、屬性、來源與棄用中繼資料儲存庫 |
| [`mailwoman/openaddresses`](https://github.com/mailwoman/openaddresses) | 1 | 用於匯入國家地址名錄的 OpenAddresses 資料來源定義分支 |
| [`mailwoman/basemaps`](https://github.com/mailwoman/basemaps) | 1 | 用於 Earth 底圖樣式與 PMTiles 建置的 Protomaps Basemaps 分支 |
| [`mailwoman/taginfo-projects`](https://github.com/mailwoman/taginfo-projects), [`mailwoman/awesome-openstreetmap`](https://github.com/mailwoman/awesome-openstreetmap) | 2 | OpenStreetMap 生態系名錄分支 |

當 Mailwoman 的地名錄清單或 OGC API 回應包含指向 `https://github.com/mailwoman` 的 `via` 連結時，該連結代表託管於此處的 Who's On First 鎖定分支。

## 其他連結

- **網站與文件：** [mailwoman.post](https://mailwoman.post)
- **瀏覽器地理編碼器（Earth）：** [earth.mailwoman.post](https://earth.mailwoman.post)
- **npm 套件：** [`mailwoman`](https://www.npmjs.com/package/mailwoman) 與 [`@mailwoman/*`](https://www.npmjs.com/org/mailwoman)
- **預訓練權重、資料集與 Space 展示：** [huggingface.co/sister-software](https://huggingface.co/sister-software)
- **歐盟原始碼鏡像：** [gitlab.opencode.de/sister-software/mailwoman](https://gitlab.opencode.de/sister-software/mailwoman)
- **目錄與參考資源：** [Interoperable Europe OSS Catalogue](https://interoperable-europe.ec.europa.eu/eu-oss-catalogue/solutions/mailwoman) · [OpenStreetMap Wiki](https://wiki.openstreetmap.org/wiki/Mailwoman)

## 授權與發行方

Mailwoman 由 **Nirrius, LLC（商業名稱為 [Sister Software](https://sister.software)）** 開發並維護。

本軟體採雙重授權：開源使用適用 **[AGPL-3.0-only](https://www.gnu.org/licenses/AGPL-3.0.html)**，閉源或專有部署適用**商業授權**。如需商業授權或工程諮詢，請聯絡 [hello@sister.software](mailto:hello@sister.software)。
