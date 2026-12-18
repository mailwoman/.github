<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-334155?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-1d40bc?style=flat-square" alt="简体中文"></a>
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

<p align="center"><strong>经过校准、检索增强的邮政地址解析器、地理编码器与空间工具集。</strong></p>

<p align="center">
  <a href="https://www.npmjs.com/package/mailwoman"><img alt="npm version" src="https://img.shields.io/npm/v/mailwoman?color=ff00b0&label=npm"></a>
  <a href="https://github.com/sister-software/mailwoman/actions/workflows/test.yml"><img alt="Tests" src="https://img.shields.io/github/actions/workflow/status/sister-software/mailwoman/test.yml?branch=main&label=tests"></a>
  <a href="https://www.bestpractices.dev/projects/13577"><img alt="OpenSSF Best Practices" src="https://www.bestpractices.dev/projects/13577/badge"></a>
  <img alt="license" src="https://img.shields.io/npm/l/mailwoman?color=663399">
  <img alt="node version" src="https://img.shields.io/node/v/mailwoman?color=339933">
</p>

<p align="center">
  <a href="https://github.com/sister-software/mailwoman"><strong>主仓库</strong></a> ·
  <a href="https://earth.mailwoman.post">在线演示（Earth）</a> ·
  <a href="https://mailwoman.post">文档</a> ·
  <a href="https://mailwoman.post/start">快速上手</a> ·
  <a href="https://huggingface.co/sister-software">Hugging Face</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/sister-software/mailwoman/main/docs/static/img/readme-terminal.svg" alt="终端会话演示：npx mailwoman parse 将自由文本地址转换为结构化 JSON 组件" width="760">
</p>

> [!NOTE]
> **正在寻找核心源代码？** Mailwoman 主 monorepo 位于 [`sister-software/mailwoman`](https://github.com/sister-software/mailwoman)，由 [Sister Software](https://github.com/sister-software) 维护。本 `mailwoman` 组织用于托管独立集成、外围工具以及 Mailwoman 地名录和底图构建所读取的开放数据分支仓库。

Mailwoman 将自由文本邮政地址解析为带标签的组件，并基于可追溯来源的 SQLite 地名录将其解析为 WGS-84 坐标。一个轻量级、非生成式神经序列标注器负责处理地址语法，地名录与邮政证据则作为软输入特征而非硬性覆盖输入模型。同一运行时可在您的进程内运行于 Node.js（ONNX Runtime）和浏览器（WebGPU 或 Rust `wasm32-simd128`），无需 Elasticsearch、PostgreSQL 或数 GB 大小的 libpostal 安装。

## 立即体验

```sh
npx mailwoman parse "1600 Amphitheatre Parkway, Mountain View, CA 94043"
```

通过 npm 包安装 CLI、神经运行时和基础权重，或直接查询托管的 Photon 兼容端点：

```sh
npm install mailwoman
curl "https://photon.mailwoman.post/api?q=berlin&limit=3"
```

查看[首次解析演练](https://mailwoman.post/start)、[库参考文档](https://mailwoman.post/reference/library)以及[支持的语言与国家/地区](https://mailwoman.post/reference/support)，了解使用详情与覆盖范围。

## Mailwoman 提供的能力

- **地址解析与格式化：** 对邮政组件（`house_number`、`street`、`locality`、`region`、`postcode`、`country` 以及单元/场所标签）进行经过校准的 BIO 序列标注，并结合 `@mailwoman/codex` 中按国家/地区划分的格式化布局。
- **带来源追踪的本地地理编码：** 基于封装的 SQLite 图层解析行政区划边界、邮政编码、街道和国家地址名录，在返回坐标的同时提供数据来源归属与认知状态。
- **原生与即插即用 HTTP 服务：** 位于端口 `9895` 的无前缀原生 HTTP API（`@mailwoman/api`），支持 OGC API Common、Features、Search 和 DGGS Part 1；同时提供协议兼容的即插即用服务，涵盖 [Nominatim](https://github.com/sister-software/mailwoman/tree/main/packages/nominatim)（`/search`、`/reverse`、`/status`）、[Photon](https://github.com/sister-software/mailwoman/tree/main/packages/photon)（`/api`、`/reverse`）和 [libpostal](https://github.com/sister-software/mailwoman/tree/main/packages/libpostal)（`/parse`、`/expand`），并支持 OpenCage 风格注释（`@mailwoman/annotations`）。
- **记录匹配与实体解析：** 地理编码优先分块、Fellegi-Sunter 评分与稳定的地址主键（`@mailwoman/match`、`@mailwoman/entity-resolution`、`@mailwoman/address-id`）。
- **兴趣点与 MCP 工具：** 基于封装的 Overture Places 图层提供场所搜索与空间汇总，通过 [`@mailwoman/mcp`](https://github.com/sister-software/mailwoman/tree/main/packages/mcp) 经由 stdio 暴露给 AI 智能体。

## 仓库结构

Mailwoman 的代码与数据分布在两个 GitHub 组织中，核心 monorepo 与外部仓库之间界限清晰。

### 核心 monorepo（`sister-software/mailwoman`）

[`github.com/sister-software/mailwoman`](https://github.com/sister-software/mailwoman) 是一个 Yarn 4 monorepo，包含 95 个工作区（在 `mailwoman`、`@mailwoman/*` 和 `create-mailwoman` 下发布了 73 个 npm 包）以及用于训练、分词、矢量瓦片生成和 WebAssembly 推理的 Rust Cargo crate。

| 领域 | 代表性包与 crate | 职责 |
| --- | --- | --- |
| 入口与流水线 | `mailwoman`, `@mailwoman/normalize`, `@mailwoman/locale-hint`, `@mailwoman/kind-classifier`, `@mailwoman/phrase-grouper` | CLI、高层流水线、确定性预处理与查询分类 |
| 神经运行时与权重 | `@mailwoman/neural`, `@mailwoman/mtf`, `@mailwoman/neural-weights-*`, `packages/trainer` | Rust 与 ONNX 推理、WebAssembly SIMD 内核、byte-stem 权重与区域叠加层 |
| 地名录与空间图层 | `@mailwoman/gazetteer`, `@mailwoman/resolver`, `@mailwoman/resolver-wof-sqlite`, `@mailwoman/postcode`, `@mailwoman/sqlite` | Who's On First 构建器、SQLite 解析器、二进制邮编索引与来源清单 |
| 原生 API、兼容服务与智能体工具 | `@mailwoman/api`, `@mailwoman/nominatim`, `@mailwoman/photon`, `@mailwoman/libpostal`, `@mailwoman/mcp` | 原生 HTTP 与 OGC API 服务、即插即用地理编码适配器、OpenCage 风格注释与 MCP 服务 |
| 记录匹配与参考数据 | `@mailwoman/codex`, `@mailwoman/match`, `@mailwoman/entity-resolution`, `@mailwoman/address-id`, `@mailwoman/evidence` | 国家地址布局、地理编码优先实体解析与类型化证据原语 |
| 界面与底图 | `@mailwoman/react`, `@mailwoman/map-tui`, `packages/earth`, `packages/hrt` | React 组件、终端盲文地图渲染器、Earth PWA 与 Hilbert Rust Tiler |

查阅[工作区目录](https://github.com/sister-software/mailwoman/blob/main/docs/engineering/reference/workspaces.mdx)，查看 monorepo 中的全部包与 crate。

### 本组织（`github.com/mailwoman`）

位于 monorepo 之外的仓库——独立桌面集成、固定版本的开放数据分支和上游地理空间镜像——维护在此处：

| 仓库或分组 | 数量 | 用途 |
| --- | --- | --- |
| [`mailwoman/qgis`](https://github.com/mailwoman/qgis) | 1 | QGIS 3.34+ / 4.x 插件，包含 Processing 算法、Search & Inspect 面板、Locator 过滤器和托管本地服务 |
| [`mailwoman/pg_mailwoman`](https://github.com/mailwoman/pg_mailwoman) | 1 | PostgreSQL / PostGIS 扩展（`pgrx`）与配套地理编码 worker |
| [`mailwoman/duckdb-mailwoman`](https://github.com/mailwoman/duckdb-mailwoman) | 1 | DuckDB 扩展，用于在 SQL 中直接进行地址解析与规范化 |
| [`mailwoman/python-starter`](https://github.com/mailwoman/python-starter), [`mailwoman/rust-starter`](https://github.com/mailwoman/rust-starter) | 2 | 使用 `mailwoman-client` 的 Copier 与 `cargo-generate` 起始模板 |
| [`mailwoman/register-validate-action`](https://github.com/mailwoman/register-validate-action) | 1 | 用于在 CI 中离线验证 ISO 19160-3 地址名录的 GitHub Action |
| `mailwoman/whosonfirst-data-admin-*` | 261 | 供 `mailwoman gazetteer build admin` 使用的 Who's On First 行政区地名仓库固定分支 |
| `mailwoman/whosonfirst-data-postalcode-*` | 213 | 用于构建邮编图层的 Who's On First 邮编仓库固定分支 |
| `mailwoman/whosonfirst-{sources,properties,placetypes,outcomes,data-deprecated}` | 5 | Who's On First 分类体系、属性、来源与弃用元数据仓库 |
| [`mailwoman/openaddresses`](https://github.com/mailwoman/openaddresses) | 1 | 用于接入国家地址名录的 OpenAddresses 数据源定义分支 |
| [`mailwoman/basemaps`](https://github.com/mailwoman/basemaps) | 1 | 用于 Earth 底图样式与 PMTiles 构建的 Protomaps Basemaps 分支 |
| [`mailwoman/taginfo-projects`](https://github.com/mailwoman/taginfo-projects), [`mailwoman/awesome-openstreetmap`](https://github.com/mailwoman/awesome-openstreetmap) | 2 | OpenStreetMap 生态目录分支 |

当 Mailwoman 的地名录清单或 OGC API 响应中包含指向 `https://github.com/mailwoman` 的 `via` 链接时，该链接指代托管于此的 Who's On First 固定分支。

## 其他渠道

- **官方网站与文档：** [mailwoman.post](https://mailwoman.post)
- **浏览器地理编码器（Earth）：** [earth.mailwoman.post](https://earth.mailwoman.post)
- **npm 包：** [`mailwoman`](https://www.npmjs.com/package/mailwoman) 与 [`@mailwoman/*`](https://www.npmjs.com/org/mailwoman)
- **预训练权重、数据集与 Space 演示：** [huggingface.co/sister-software](https://huggingface.co/sister-software)
- **欧盟源码镜像：** [gitlab.opencode.de/sister-software/mailwoman](https://gitlab.opencode.de/sister-software/mailwoman)
- **目录与参考条目：** [Interoperable Europe OSS Catalogue](https://interoperable-europe.ec.europa.eu/eu-oss-catalogue/solutions/mailwoman) · [OpenStreetMap Wiki](https://wiki.openstreetmap.org/wiki/Mailwoman)

## 许可证与发布方

Mailwoman 由 **Nirrius, LLC（商业运营名：[Sister Software](https://sister.software)）** 开发和维护。

本软件采用双重许可：开源使用适用 **[AGPL-3.0-only](https://www.gnu.org/licenses/AGPL-3.0.html)**，闭源或专有部署适用**商业许可证**。如需商业授权或工程咨询，请联系 [hello@sister.software](mailto:hello@sister.software)。
