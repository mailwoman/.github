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
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-334155?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-1d40bc?style=flat-square" alt="한국어"></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sister-software/mailwoman/main/docs/static/img/mailwoman-seal-magenta.svg">
    <img src="https://raw.githubusercontent.com/sister-software/mailwoman/main/docs/static/img/mailwoman-seal-navy.svg" alt="Mailwoman seal" width="88" height="88">
  </picture>
</p>

<h1 align="center">Mailwoman</h1>

<p align="center"><strong>보정된 검색 증강 우편 주소 파서, 지오코더 및 공간 데이터 툴킷입니다.</strong></p>

<p align="center">
  <a href="https://www.npmjs.com/package/mailwoman"><img alt="npm version" src="https://img.shields.io/npm/v/mailwoman?color=ff00b0&label=npm"></a>
  <a href="https://github.com/sister-software/mailwoman/actions/workflows/test.yml"><img alt="Tests" src="https://img.shields.io/github/actions/workflow/status/sister-software/mailwoman/test.yml?branch=main&label=tests"></a>
  <a href="https://www.bestpractices.dev/projects/13577"><img alt="OpenSSF Best Practices" src="https://www.bestpractices.dev/projects/13577/badge"></a>
  <img alt="license" src="https://img.shields.io/npm/l/mailwoman?color=663399">
  <img alt="node version" src="https://img.shields.io/node/v/mailwoman?color=339933">
</p>

<p align="center">
  <a href="https://github.com/sister-software/mailwoman"><strong>메인 저장소</strong></a> ·
  <a href="https://earth.mailwoman.post">라이브 데모 (Earth)</a> ·
  <a href="https://mailwoman.post">문서</a> ·
  <a href="https://mailwoman.post/start">시작하기</a> ·
  <a href="https://huggingface.co/sister-software">Hugging Face</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/sister-software/mailwoman/main/docs/static/img/readme-terminal.svg" alt="npx mailwoman parse가 자유 텍스트 주소를 구조화된 JSON 구성 요소로 변환하는 터미널 세션" width="760">
</p>

> [!NOTE]
> **핵심 소스 코드를 찾고 계신가요?** Mailwoman의 메인 모노레포는 [Sister Software](https://github.com/sister-software)가 유지 관리하는 [`sister-software/mailwoman`](https://github.com/sister-software/mailwoman)에 있습니다. 이 `mailwoman` 조직은 독립형 통합 패키지, 보조 도구, 그리고 Mailwoman의 지명 사전(gazetteer)과 베이스맵 빌드가 참조하는 오픈 데이터 포크를 호스팅합니다.

Mailwoman은 자유 텍스트 우편 주소를 레이블이 지정된 구성 요소로 분해하고 출처가 추적되는 SQLite 지명 사전을 바탕으로 WGS-84 좌표로 해석합니다. 소형 비생성 신경망 시퀀스 레이블러가 주소 문법을 담당하며, 지명 사전과 우편 근거는 강제 덮어쓰기가 아닌 소프트 입력 특징으로 모델에 전달됩니다. 동일한 런타임이 Elasticsearch, PostgreSQL 또는 수 기가바이트 규모의 libpostal 설치 없이 Node.js(ONNX Runtime)와 브라우저(WebGPU 또는 Rust `wasm32-simd128`)의 동일 프로세스 내에서 동작합니다.

## 사용해 보기

```sh
npx mailwoman parse "1600 Amphitheatre Parkway, Mountain View, CA 94043"
```

CLI, 신경망 런타임 및 기본 가중치를 npm 패키지로 설치하거나 호스팅된 Photon 호환 엔드포인트에 직접 질의할 수 있습니다.

```sh
npm install mailwoman
curl "https://photon.mailwoman.post/api?q=berlin&limit=3"
```

사용법과 지원 범위에 대한 자세한 내용은 [첫 파싱 안내](https://mailwoman.post/start), [라이브러리 레퍼런스](https://mailwoman.post/reference/library) 및 [지원 언어 및 국가](https://mailwoman.post/reference/support)를 참고하세요.

## Mailwoman이 제공하는 기능

- **주소 파싱 및 포매팅:** 우편 구성 요소(`house_number`, `street`, `locality`, `region`, `postcode`, `country` 및 동·호수/장소 태그)에 대한 보정된 BIO 시퀀스 레이블링과 `@mailwoman/codex`의 국가별 주소 형식 레이아웃을 결합합니다.
- **출처 추적이 포함된 로컬 지오코딩:** 행정 경계, 우편번호, 도로 및 국가 주소 등록부를 담은 봉인된 SQLite 레이어를 기준으로 주소를 해석하여 좌표와 함께 출처 표시 및 인식 상태를 반환합니다.
- **네이티브 및 드롭인 HTTP 서버:** 포트 `9895`에서 OGC API Common, Features, Search, DGGS Part 1을 지원하는 무접두사 네이티브 HTTP API(`@mailwoman/api`)와 더불어, [Nominatim](https://github.com/sister-software/mailwoman/tree/main/packages/nominatim)(`/search`, `/reverse`, `/status`), [Photon](https://github.com/sister-software/mailwoman/tree/main/packages/photon)(`/api`, `/reverse`), [libpostal](https://github.com/sister-software/mailwoman/tree/main/packages/libpostal)(`/parse`, `/expand`)용 프로토콜 호환 드롭인 서버와 OpenCage 스타일 주석(`@mailwoman/annotations`)을 제공합니다.
- **레코드 매칭 및 엔티티 해석:** 지오코딩 우선 블로킹, Fellegi-Sunter 점수 산정 및 안정적인 주소 기본 키(`@mailwoman/match`, `@mailwoman/entity-resolution`, `@mailwoman/address-id`)를 지원합니다.
- **관심 지점(POI) 및 MCP 도구:** 봉인된 Overture Places 레이어를 대상으로 장소 검색과 공간 집계를 제공하며, [`@mailwoman/mcp`](https://github.com/sister-software/mailwoman/tree/main/packages/mcp)를 통해 stdio로 AI 에이전트에 노출합니다.

## 저장소 구조

Mailwoman의 코드와 데이터는 핵심 모노레포와 외부 저장소 간의 명확한 경계를 두고 두 GitHub 조직에 걸쳐 구성됩니다.

### 핵심 모노레포 (`sister-software/mailwoman`)

[`github.com/sister-software/mailwoman`](https://github.com/sister-software/mailwoman)은 95개 워크스페이스(`mailwoman`, `@mailwoman/*`, `create-mailwoman` 하위에 배포된 73개 npm 패키지)와 학습, 토크나이징, 벡터 타일링 및 WebAssembly 추론용 Rust Cargo 크레이트를 포함하는 Yarn 4 모노레포입니다.

| 영역 | 대표 패키지 및 크레이트 | 역할 |
| --- | --- | --- |
| 진입점 및 파이프라인 | `mailwoman`, `@mailwoman/normalize`, `@mailwoman/locale-hint`, `@mailwoman/kind-classifier`, `@mailwoman/phrase-grouper` | CLI, 고수준 파이프라인, 결정론적 전처리 및 질의 분류 |
| 신경망 런타임 및 가중치 | `@mailwoman/neural`, `@mailwoman/mtf`, `@mailwoman/neural-weights-*`, `packages/trainer` | Rust 및 ONNX 추론, WebAssembly SIMD 커널, byte-stem 가중치 및 로케일 오버레이 |
| 지명 사전 및 공간 레이어 | `@mailwoman/gazetteer`, `@mailwoman/resolver`, `@mailwoman/resolver-wof-sqlite`, `@mailwoman/postcode`, `@mailwoman/sqlite` | Who's On First 빌더, SQLite 리졸버, 바이너리 우편번호 인덱스 및 출처 매니페스트 |
| 네이티브 API, 드롭인 및 에이전트 도구 | `@mailwoman/api`, `@mailwoman/nominatim`, `@mailwoman/photon`, `@mailwoman/libpostal`, `@mailwoman/mcp` | 네이티브 HTTP 및 OGC API 서버, 드롭인 지오코더 어댑터, OpenCage 스타일 주석 및 MCP 서버 |
| 레코드 매칭 및 참조 데이터 | `@mailwoman/codex`, `@mailwoman/match`, `@mailwoman/entity-resolution`, `@mailwoman/address-id`, `@mailwoman/evidence` | 국가별 주소 레이아웃, 지오코딩 우선 엔티티 해석 및 타입 지정 근거 프리미티브 |
| UI 및 베이스맵 | `@mailwoman/react`, `@mailwoman/map-tui`, `packages/earth`, `packages/hrt` | React 컴포넌트, 터미널 점자 지도 렌더러, Earth PWA 및 Hilbert Rust Tiler |

모노레포의 모든 패키지와 크레이트는 [워크스페이스 카탈로그](https://github.com/sister-software/mailwoman/blob/main/docs/engineering/reference/workspaces.mdx)에서 확인할 수 있습니다.

### 이 조직 (`github.com/mailwoman`)

모노레포 외부에 존재하는 저장소(독립형 데스크톱 통합, 고정된 오픈 데이터 포크, 업스트림 지리공간 미러)는 이곳에서 관리됩니다.

| 저장소 또는 그룹 | 수량 | 목적 |
| --- | --- | --- |
| [`mailwoman/qgis`](https://github.com/mailwoman/qgis) | 1 | Processing 알고리즘, Search & Inspect 도크, Locator 필터 및 관리형 로컬 서버를 갖춘 QGIS 3.34+ / 4.x 플러그인 |
| [`mailwoman/pg_mailwoman`](https://github.com/mailwoman/pg_mailwoman) | 1 | PostgreSQL / PostGIS 확장(`pgrx`) 및 보조 지오코딩 워커 |
| [`mailwoman/duckdb-mailwoman`](https://github.com/mailwoman/duckdb-mailwoman) | 1 | SQL 내에서 직접 주소 파싱과 정규화를 수행하는 DuckDB 확장 |
| [`mailwoman/python-starter`](https://github.com/mailwoman/python-starter), [`mailwoman/rust-starter`](https://github.com/mailwoman/rust-starter) | 2 | `mailwoman-client`를 사용하는 Copier 및 `cargo-generate` 스타터 템플릿 |
| [`mailwoman/register-validate-action`](https://github.com/mailwoman/register-validate-action) | 1 | CI에서 ISO 19160-3 주소 등록부를 오프라인으로 검증하는 GitHub Action |
| `mailwoman/whosonfirst-data-admin-*` | 261 | `mailwoman gazetteer build admin`에서 사용하는 Who's On First 행정 지명 저장소의 고정 포크 |
| `mailwoman/whosonfirst-data-postalcode-*` | 213 | 우편번호 레이어 구축에 사용하는 Who's On First 우편번호 저장소의 고정 포크 |
| `mailwoman/whosonfirst-{sources,properties,placetypes,outcomes,data-deprecated}` | 5 | Who's On First 분류 체계, 속성, 출처 및 지원 중단 메타데이터 저장소 |
| [`mailwoman/openaddresses`](https://github.com/mailwoman/openaddresses) | 1 | 국가 주소 등록부 수집을 위한 OpenAddresses 소스 정의 포크 |
| [`mailwoman/basemaps`](https://github.com/mailwoman/basemaps) | 1 | Earth 베이스맵 스타일과 PMTiles 빌드에 사용하는 Protomaps Basemaps 포크 |
| [`mailwoman/taginfo-projects`](https://github.com/mailwoman/taginfo-projects), [`mailwoman/awesome-openstreetmap`](https://github.com/mailwoman/awesome-openstreetmap) | 2 | OpenStreetMap 생태계 레지스트리 포크 |

Mailwoman의 지명 사전 매니페스트나 OGC API 응답에 `https://github.com/mailwoman`을 가리키는 `via` 링크가 포함되어 있다면, 이는 이곳에 호스팅된 고정 Who's On First 포크를 나타냅니다.

## Mailwoman의 다른 배포처

- **웹사이트 및 문서:** [mailwoman.post](https://mailwoman.post)
- **브라우저 지오코더 (Earth):** [earth.mailwoman.post](https://earth.mailwoman.post)
- **npm 패키지:** [`mailwoman`](https://www.npmjs.com/package/mailwoman) 및 [`@mailwoman/*`](https://www.npmjs.com/org/mailwoman)
- **사전 학습 가중치, 데이터셋 및 Space 데모:** [huggingface.co/sister-software](https://huggingface.co/sister-software)
- **EU 소스 미러:** [gitlab.opencode.de/sister-software/mailwoman](https://gitlab.opencode.de/sister-software/mailwoman)
- **카탈로그 및 참고 자료:** [Interoperable Europe OSS Catalogue](https://interoperable-europe.ec.europa.eu/eu-oss-catalogue/solutions/mailwoman) · [OpenStreetMap Wiki](https://wiki.openstreetmap.org/wiki/Mailwoman)

## 라이선스 및 발행자

Mailwoman은 **Nirrius, LLC(상호: [Sister Software](https://sister.software))**가 개발하고 유지 관리합니다.

이 소프트웨어는 오픈 소스 용도를 위한 **[AGPL-3.0-only](https://www.gnu.org/licenses/AGPL-3.0.html)**와 비공개 소스 또는 독점 배포를 위한 **상용 라이선스**의 이중 라이선스로 제공됩니다. 상용 라이선스 또는 엔지니어링 문의는 [hello@sister.software](mailto:hello@sister.software)로 연락해 주세요.
