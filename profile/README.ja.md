<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-334155?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-1d40bc?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sister-software/mailwoman/main/docs/static/img/mailwoman-seal-magenta.svg">
    <img src="https://raw.githubusercontent.com/sister-software/mailwoman/main/docs/static/img/mailwoman-seal-navy.svg" alt="Mailwoman seal" width="88" height="88">
  </picture>
</p>

<h1 align="center">Mailwoman</h1>

<p align="center"><strong>キャリブレーション済みの検索拡張型郵便住所パーサー、ジオコーダー、および空間データツールキット。</strong></p>

<p align="center">
  <a href="https://www.npmjs.com/package/mailwoman"><img alt="npm version" src="https://img.shields.io/npm/v/mailwoman?color=ff00b0&label=npm"></a>
  <a href="https://github.com/sister-software/mailwoman/actions/workflows/test.yml"><img alt="Tests" src="https://img.shields.io/github/actions/workflow/status/sister-software/mailwoman/test.yml?branch=main&label=tests"></a>
  <a href="https://www.bestpractices.dev/projects/13577"><img alt="OpenSSF Best Practices" src="https://www.bestpractices.dev/projects/13577/badge"></a>
  <img alt="license" src="https://img.shields.io/npm/l/mailwoman?color=663399">
  <img alt="node version" src="https://img.shields.io/node/v/mailwoman?color=339933">
</p>

<p align="center">
  <a href="https://github.com/sister-software/mailwoman"><strong>メインリポジトリ</strong></a> ·
  <a href="https://earth.mailwoman.post">ライブデモ（Earth）</a> ·
  <a href="https://mailwoman.post">ドキュメント</a> ·
  <a href="https://mailwoman.post/start">はじめに</a> ·
  <a href="https://huggingface.co/sister-software">Hugging Face</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/sister-software/mailwoman/main/docs/static/img/readme-terminal.svg" alt="npx mailwoman parse が自由形式の住所を構造化 JSON コンポーネントへ変換するターミナル画面" width="760">
</p>

> [!NOTE]
> **コアソースコードをお探しですか？** Mailwoman のメインモノレポは [`sister-software/mailwoman`](https://github.com/sister-software/mailwoman) にあり、[Sister Software](https://github.com/sister-software) が保守しています。この `mailwoman` Organization では、独立した統合ツール、サテライトツール、および Mailwoman の地名辞典（ガゼティア）やベースマップのビルドが参照するオープンデータのフォークを管理しています。

Mailwoman は自由形式の郵便住所をラベル付きコンポーネントへ分解し、来歴管理された SQLite ガゼティアに照合して WGS-84 座標へ解決します。小型の非生成型ニューラル系列ラベラーが住所の文法を担い、ガゼティアや郵便に関する根拠は強制的な上書きではなくソフトな入力特徴量としてモデルへ渡されます。同一のランタイムが、Elasticsearch や PostgreSQL、数ギガバイトに及ぶ libpostal 環境を必要とせず、Node.js（ONNX Runtime）およびブラウザー（WebGPU または Rust `wasm32-simd128`）の同一プロセス内で動作します。

## 試してみる

```sh
npx mailwoman parse "1600 Amphitheatre Parkway, Mountain View, CA 94043"
```

CLI、ニューラルランタイム、基本ウェイトを npm パッケージとしてインストールするか、ホストされている Photon 互換エンドポイントへ直接問い合わせることができます。

```sh
npm install mailwoman
curl "https://photon.mailwoman.post/api?q=berlin&limit=3"
```

詳しい使い方や対応範囲については、[最初のパース手順](https://mailwoman.post/start)、[ライブラリリファレンス](https://mailwoman.post/reference/library)、および[対応言語と国](https://mailwoman.post/reference/support)を参照してください。

## Mailwoman が提供するもの

- **住所のパースとフォーマット：** 郵便コンポーネント（`house_number`、`street`、`locality`、`region`、`postcode`、`country`、および部屋番号・施設タグ）に対するキャリブレーション済み BIO 系列ラベリングと、`@mailwoman/codex` による国別フォーマットレイアウト。
- **来歴付きローカルジオコーディング：** 行政界、郵便番号、道路、国の住所レジストリを収めた封印済み SQLite レイヤーに対して解決を行い、座標とともに出典情報と認識ステータスを返却。
- **ネイティブおよびドロップイン HTTP サーバー：** ポート `9895` で動作する OGC API Common・Features・Search・DGGS Part 1 対応のプレフィックスなしネイティブ HTTP API（`@mailwoman/api`）に加え、[Nominatim](https://github.com/sister-software/mailwoman/tree/main/packages/nominatim)（`/search`、`/reverse`、`/status`）、[Photon](https://github.com/sister-software/mailwoman/tree/main/packages/photon)（`/api`、`/reverse`）、[libpostal](https://github.com/sister-software/mailwoman/tree/main/packages/libpostal)（`/parse`、`/expand`）向けのプロトコル互換ドロップインサーバーと OpenCage 風アノテーション（`@mailwoman/annotations`）。
- **レコード照合とエンティティ解決：** ジオコーディング優先ブロッキング、Fellegi-Sunter スコアリング、および安定した住所主キー（`@mailwoman/match`、`@mailwoman/entity-resolution`、`@mailwoman/address-id`）。
- **POI と MCP ツール：** 封印済み Overture Places レイヤーに対する施設検索と空間集計を提供し、[`@mailwoman/mcp`](https://github.com/sister-software/mailwoman/tree/main/packages/mcp) を通じて stdio 経由で AI エージェントに公開。

## リポジトリ構成

Mailwoman のコードとデータは、コアモノレポと外部リポジトリの明確な境界のもとで 2 つの GitHub Organization に分かれています。

### コアモノレポ（`sister-software/mailwoman`）

[`github.com/sister-software/mailwoman`](https://github.com/sister-software/mailwoman) は 95 個のワークスペース（`mailwoman`、`@mailwoman/*`、`create-mailwoman` 配下に公開された 73 個の npm パッケージ）と、学習・トークナイズ・ベクタータイリング・WebAssembly 推論用の Rust Cargo クレートを含む Yarn 4 モノレポです。

| 領域 | 主なパッケージとクレート | 役割 |
| --- | --- | --- |
| エントリーポイントとパイプライン | `mailwoman`, `@mailwoman/normalize`, `@mailwoman/locale-hint`, `@mailwoman/kind-classifier`, `@mailwoman/phrase-grouper` | CLI、高水準パイプライン、決定論的前処理、クエリ分類 |
| ニューラルランタイムとウェイト | `@mailwoman/neural`, `@mailwoman/mtf`, `@mailwoman/neural-weights-*`, `packages/trainer` | Rust および ONNX 推論、WebAssembly SIMD カーネル、byte-stem ウェイト、ロケールオーバーレイ |
| ガゼティアと空間レイヤー | `@mailwoman/gazetteer`, `@mailwoman/resolver`, `@mailwoman/resolver-wof-sqlite`, `@mailwoman/postcode`, `@mailwoman/sqlite` | Who's On First ビルダー、SQLite リゾルバー、バイナリ郵便番号インデックス、来歴マニフェスト |
| ネイティブ API・ドロップイン・エージェントツール | `@mailwoman/api`, `@mailwoman/nominatim`, `@mailwoman/photon`, `@mailwoman/libpostal`, `@mailwoman/mcp` | ネイティブ HTTP・OGC API サーバー、ドロップインジオコーダーアダプター、OpenCage 風アノテーション、MCP サーバー |
| レコード照合と参照データ | `@mailwoman/codex`, `@mailwoman/match`, `@mailwoman/entity-resolution`, `@mailwoman/address-id`, `@mailwoman/evidence` | 国別住所レイアウト、ジオコーディング優先エンティティ解決、型付き根拠プリミティブ |
| UI とベースマップ | `@mailwoman/react`, `@mailwoman/map-tui`, `packages/earth`, `packages/hrt` | React コンポーネント、ターミナル点字地図レンダラー、Earth PWA、Hilbert Rust Tiler |

モノレポ内の全パッケージとクレートについては[ワークスペースカタログ](https://github.com/sister-software/mailwoman/blob/main/docs/engineering/reference/workspaces.mdx)をご覧ください。

### この Organization（`github.com/mailwoman`）

モノレポ外に置かれるリポジトリ（独立したデスクトップ統合、バージョン固定されたオープンデータのフォーク、上流の地理空間ミラー）はここで管理されています。

| リポジトリまたはグループ | 数 | 目的 |
| --- | --- | --- |
| [`mailwoman/qgis`](https://github.com/mailwoman/qgis) | 1 | Processing アルゴリズム、Search & Inspect ドック、Locator フィルター、マネージドローカルサーバーを備えた QGIS 3.34+ / 4.x プラグイン |
| [`mailwoman/pg_mailwoman`](https://github.com/mailwoman/pg_mailwoman) | 1 | PostgreSQL / PostGIS 拡張（`pgrx`）および付属ジオコーディングワーカー |
| [`mailwoman/duckdb-mailwoman`](https://github.com/mailwoman/duckdb-mailwoman) | 1 | SQL 内で直接住所をパース・正規化する DuckDB 拡張 |
| [`mailwoman/python-starter`](https://github.com/mailwoman/python-starter), [`mailwoman/rust-starter`](https://github.com/mailwoman/rust-starter) | 2 | `mailwoman-client` を使用する Copier および `cargo-generate` 用スターターテンプレート |
| [`mailwoman/register-validate-action`](https://github.com/mailwoman/register-validate-action) | 1 | CI 上で ISO 19160-3 住所レジストリをオフライン検証する GitHub Action |
| `mailwoman/whosonfirst-data-admin-*` | 261 | `mailwoman gazetteer build admin` が使用する Who's On First 行政地名リポジトリの固定フォーク |
| `mailwoman/whosonfirst-data-postalcode-*` | 213 | 郵便番号レイヤー構築に使用する Who's On First 郵便番号リポジトリの固定フォーク |
| `mailwoman/whosonfirst-{sources,properties,placetypes,outcomes,data-deprecated}` | 5 | Who's On First の分類体系・プロパティ・出典・廃止メタデータリポジトリ |
| [`mailwoman/openaddresses`](https://github.com/mailwoman/openaddresses) | 1 | 国の住所レジストリ取り込み用 OpenAddresses ソース定義のフォーク |
| [`mailwoman/basemaps`](https://github.com/mailwoman/basemaps) | 1 | Earth ベースマップスタイルおよび PMTiles ビルドに使用する Protomaps Basemaps のフォーク |
| [`mailwoman/taginfo-projects`](https://github.com/mailwoman/taginfo-projects), [`mailwoman/awesome-openstreetmap`](https://github.com/mailwoman/awesome-openstreetmap) | 2 | OpenStreetMap エコシステム登録簿のフォーク |

Mailwoman のガゼティアマニフェストや OGC API レスポンスに `https://github.com/mailwoman` への `via` リンクが含まれる場合、そのリンクはここにホストされている固定版 Who's On First フォークを指します。

## その他の関連先

- **ウェブサイトとドキュメント：** [mailwoman.post](https://mailwoman.post)
- **ブラウザー版ジオコーダー（Earth）：** [earth.mailwoman.post](https://earth.mailwoman.post)
- **npm パッケージ：** [`mailwoman`](https://www.npmjs.com/package/mailwoman) および [`@mailwoman/*`](https://www.npmjs.com/org/mailwoman)
- **事前学習済みウェイト・データセット・Space デモ：** [huggingface.co/sister-software](https://huggingface.co/sister-software)
- **EU ソースミラー：** [gitlab.opencode.de/sister-software/mailwoman](https://gitlab.opencode.de/sister-software/mailwoman)
- **カタログとリファレンス：** [Interoperable Europe OSS Catalogue](https://interoperable-europe.ec.europa.eu/eu-oss-catalogue/solutions/mailwoman) · [OpenStreetMap Wiki](https://wiki.openstreetmap.org/wiki/Mailwoman)

## ライセンスと発行元

Mailwoman は **Nirrius, LLC（商号：[Sister Software](https://sister.software)）** によって開発・保守されています。

本ソフトウェアは、オープンソース利用向けの **[AGPL-3.0-only](https://www.gnu.org/licenses/AGPL-3.0.html)** と、クローズドソースまたはプロプライエタリ展開向けの**商用ライセンス**のデュアルライセンスで提供されます。商用ライセンスや技術に関するお問い合わせは [hello@sister.software](mailto:hello@sister.software) までご連絡ください。
