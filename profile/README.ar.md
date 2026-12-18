<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/lang-English-334155?style=flat-square" alt="English"></a>
  <a href="./README.de.md"><img src="https://img.shields.io/badge/lang-Deutsch-334155?style=flat-square" alt="Deutsch"></a>
  <a href="./README.es.md"><img src="https://img.shields.io/badge/lang-Espa%C3%B1ol-334155?style=flat-square" alt="Español"></a>
  <a href="./README.fr.md"><img src="https://img.shields.io/badge/lang-Fran%C3%A7ais-334155?style=flat-square" alt="Français"></a>
  <a href="./README.it.md"><img src="https://img.shields.io/badge/lang-Italiano-334155?style=flat-square" alt="Italiano"></a>
  <a href="./README.pt-BR.md"><img src="https://img.shields.io/badge/lang-Portugu%C3%AAs%20(BR)-334155?style=flat-square" alt="Português (Brasil)"></a>
  <a href="./README.ar.md"><img src="https://img.shields.io/badge/lang-%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-1d40bc?style=flat-square" alt="العربية"></a>
  <a href="./README.zh-Hans.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="简体中文"></a>
  <a href="./README.zh-Hant.md"><img src="https://img.shields.io/badge/lang-%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-334155?style=flat-square" alt="繁體中文"></a>
  <a href="./README.ja.md"><img src="https://img.shields.io/badge/lang-%E6%97%A5%E6%9C%AC%E8%AA%9E-334155?style=flat-square" alt="日本語"></a>
  <a href="./README.ko.md"><img src="https://img.shields.io/badge/lang-%ED%95%9C%EA%B5%AD%EC%96%B4-334155?style=flat-square" alt="한국어"></a>
</p>

<div dir="rtl">

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sister-software/mailwoman/main/docs/static/img/mailwoman-seal-magenta.svg">
    <img src="https://raw.githubusercontent.com/sister-software/mailwoman/main/docs/static/img/mailwoman-seal-navy.svg" alt="Mailwoman seal" width="88" height="88">
  </picture>
</p>

<h1 align="center">Mailwoman</h1>

<p align="center"><strong>محلّل عناوين بريدية مُعاير ومُعزّز بالاسترجاع، ومُرمّز جغرافي، ومجموعة أدوات مكانية.</strong></p>

<p align="center">
  <a href="https://www.npmjs.com/package/mailwoman"><img alt="npm version" src="https://img.shields.io/npm/v/mailwoman?color=ff00b0&label=npm"></a>
  <a href="https://github.com/sister-software/mailwoman/actions/workflows/test.yml"><img alt="Tests" src="https://img.shields.io/github/actions/workflow/status/sister-software/mailwoman/test.yml?branch=main&label=tests"></a>
  <a href="https://www.bestpractices.dev/projects/13577"><img alt="OpenSSF Best Practices" src="https://www.bestpractices.dev/projects/13577/badge"></a>
  <img alt="license" src="https://img.shields.io/npm/l/mailwoman?color=663399">
  <img alt="node version" src="https://img.shields.io/node/v/mailwoman?color=339933">
</p>

<p align="center">
  <a href="https://github.com/sister-software/mailwoman"><strong>المستودع الرئيسي</strong></a> ·
  <a href="https://earth.mailwoman.post">العرض التفاعلي (Earth)</a> ·
  <a href="https://mailwoman.post">التوثيق</a> ·
  <a href="https://mailwoman.post/start">البدء السريع</a> ·
  <a href="https://huggingface.co/sister-software">Hugging Face</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/sister-software/mailwoman/main/docs/static/img/readme-terminal.svg" alt="جلسة طرفية توضح كيف يحوّل npx mailwoman parse عنواناً بنص حر إلى مكونات JSON مهيكلة" width="760">
</p>

> [!NOTE]
> **هل تبحث عن الشفرة المصدرية الأساسية؟** يوجد المستودع الموحد الرئيسي لـ Mailwoman في [`sister-software/mailwoman`](https://github.com/sister-software/mailwoman)، وتتولى صيانته [Sister Software](https://github.com/sister-software). وتستضيف مؤسسة `mailwoman` هذه التكاملات المستقلة والأدوات التابعة وتفرعات البيانات المفتوحة التي تعتمد عليها عمليات بناء المعاجم الجغرافية وخرائط الأساس في Mailwoman.

يحوّل Mailwoman العناوين البريدية المكتوبة بنص حر إلى مكونات موسومة ويُعيّنها إلى إحداثيات WGS-84 مقابل معاجم جغرافية في SQLite مع تتبّع المصدر. يتولى نموذج عصبي صغير غير توليدي لوسم التسلسلات قواعد بنية العنوان، بينما تصل الأدلة الجغرافية والبريدية إلى النموذج كميزات إدخال مرنة لا كتجاوزات صارمة. تعمل بيئة التشغيل نفسها داخل عمليتك مباشرةً في Node.js (عبر ONNX Runtime) وفي المتصفح (عبر WebGPU أو Rust `wasm32-simd128`)، من دون الحاجة إلى Elasticsearch أو PostgreSQL أو تثبيت libpostal بحجم عدة غيغابايت.

## جرّبه الآن

```sh
npx mailwoman parse "1600 Amphitheatre Parkway, Mountain View, CA 94043"
```

ثبّت أداة سطر الأوامر وبيئة التشغيل العصبية والأوزان الأساسية كحزمة npm، أو استعلم مباشرةً من نقطة النهاية المستضافة المتوافقة مع Photon:

```sh
npm install mailwoman
curl "https://photon.mailwoman.post/api?q=berlin&limit=3"
```

اطّلع على [دليل التحليل الأول](https://mailwoman.post/start) و[مرجع المكتبة](https://mailwoman.post/reference/library) و[اللغات والدول المدعومة](https://mailwoman.post/reference/support) لمعرفة تفاصيل الاستخدام وحدود التغطية.

## ما يوفّره Mailwoman

- **تحليل العناوين وتنسيقها:** وسم تسلسلات BIO مُعاير لمكونات العنوان البريدي (`house_number` و`street` و`locality` و`region` و`postcode` و`country` ووسوم الوحدات والأماكن)، مقترناً بقوالب تنسيق خاصة بكل دولة في `@mailwoman/codex`.
- **ترميز جغرافي محلي مع تتبّع المصدر:** تعيين مقابل طبقات SQLite مختومة للحدود الإدارية والرموز البريدية والشوارع وسجلات العناوين الوطنية، مع إرجاع إسناد المصدر والحالة المعرفية إلى جانب الإحداثيات.
- **خوادم HTTP أصلية وبديلة متوافقة:** واجهة برمجة تطبيقات HTTP أصلية بلا بادئة (`@mailwoman/api`) تدعم OGC API Common وFeatures وSearch وDGGS Part 1 على المنفذ `9895`، بالإضافة إلى خوادم بديلة متوافقة على مستوى البروتوكول لكل من [Nominatim](https://github.com/sister-software/mailwoman/tree/main/packages/nominatim) (`/search` و`/reverse` و`/status`) و[Photon](https://github.com/sister-software/mailwoman/tree/main/packages/photon) (`/api` و`/reverse`) و[libpostal](https://github.com/sister-software/mailwoman/tree/main/packages/libpostal) (`/parse` و`/expand`) مع تعليقات توضيحية بأسلوب OpenCage (`@mailwoman/annotations`).
- **مطابقة السجلات وحل الكيانات:** التجميع القائم على الترميز الجغرافي، وتقييم Fellegi-Sunter، ومفاتيح أولية مستقرة للعناوين (`@mailwoman/match` و`@mailwoman/entity-resolution` و`@mailwoman/address-id`).
- **نقاط الاهتمام وأدوات MCP:** البحث عن الأماكن والتجميعات المكانية عبر طبقات Overture Places المختومة، مُتاحة لوكلاء الذكاء الاصطناعي عبر stdio من خلال [`@mailwoman/mcp`](https://github.com/sister-software/mailwoman/tree/main/packages/mcp).

## بنية المستودعات

يمتد كود Mailwoman وبياناته عبر مؤسستين على GitHub بحدود واضحة بين المستودع الموحد الأساسي والمستودعات الخارجية.

### المستودع الموحد الأساسي (`sister-software/mailwoman`)

يُعد [`github.com/sister-software/mailwoman`](https://github.com/sister-software/mailwoman) مستودعاً موحداً يعتمد Yarn 4 ويضم 95 مساحة عمل (73 حزمة npm منشورة تحت `mailwoman` و`@mailwoman/*` و`create-mailwoman`) إلى جانب حزم Cargo بلغة Rust للتدريب والتقطيع وتوليد البلاط المتجهي والاستدلال عبر WebAssembly.

| المجال | الحزم والوحدات التمثيلية | الدور |
| --- | --- | --- |
| نقطة الدخول وخط المعالجة | `mailwoman`, `@mailwoman/normalize`, `@mailwoman/locale-hint`, `@mailwoman/kind-classifier`, `@mailwoman/phrase-grouper` | أداة سطر الأوامر، خط المعالجة عالي المستوى، المعالجة المسبقة الحتمية وتصنيف الاستعلامات |
| بيئة التشغيل العصبية والأوزان | `@mailwoman/neural`, `@mailwoman/mtf`, `@mailwoman/neural-weights-*`, `packages/trainer` | الاستدلال عبر Rust وONNX، نواة WebAssembly SIMD، أوزان byte-stem وطبقات اللغات |
| المعجم الجغرافي والطبقات المكانية | `@mailwoman/gazetteer`, `@mailwoman/resolver`, `@mailwoman/resolver-wof-sqlite`, `@mailwoman/postcode`, `@mailwoman/sqlite` | أدوات بناء Who's On First، محللات SQLite، فهارس الرموز البريدية الثنائية وبيانات المصدر |
| واجهات API الأصلية والبديلة وأدوات الوكلاء | `@mailwoman/api`, `@mailwoman/nominatim`, `@mailwoman/photon`, `@mailwoman/libpostal`, `@mailwoman/mcp` | خادم HTTP وOGC API الأصلي، محوّلات الترميز الجغرافي البديلة، تعليقات OpenCage وخادم MCP |
| مطابقة السجلات والبيانات المرجعية | `@mailwoman/codex`, `@mailwoman/match`, `@mailwoman/entity-resolution`, `@mailwoman/address-id`, `@mailwoman/evidence` | قوالب العناوين حسب الدولة، حل الكيانات القائم على الترميز الجغرافي وأساسيات الأدلة المطبّعة |
| واجهة المستخدم وخرائط الأساس | `@mailwoman/react`, `@mailwoman/map-tui`, `packages/earth`, `packages/hrt` | مكونات React، عارض خرائط برايل الطرفي، تطبيق Earth PWA ومُقطّع Hilbert Rust Tiler |

اقرأ [فهرس مساحات العمل](https://github.com/sister-software/mailwoman/blob/main/docs/engineering/reference/workspaces.mdx) للاطلاع على جميع الحزم ووحدات Cargo في المستودع الموحد.

### هذه المؤسسة (`github.com/mailwoman`)

تُدار هنا المستودعات التي تقع خارج المستودع الموحد — مثل تكاملات سطح المكتب المستقلة وتفرعات البيانات المفتوحة المثبتة ونسخ البيانات الجغرافية المكانية المطابقة للمصدر:

| المستودع أو المجموعة | العدد | الغرض |
| --- | --- | --- |
| [`mailwoman/qgis`](https://github.com/mailwoman/qgis) | 1 | إضافة QGIS 3.34+ / 4.x تتضمن خوارزميات Processing ولوحة Search & Inspect ومرشّح Locator وخادماً محلياً مُداراً |
| [`mailwoman/pg_mailwoman`](https://github.com/mailwoman/pg_mailwoman) | 1 | امتداد PostgreSQL / PostGIS (`pgrx`) وعامل ترميز جغرافي مرافق |
| [`mailwoman/duckdb-mailwoman`](https://github.com/mailwoman/duckdb-mailwoman) | 1 | امتداد DuckDB لتحليل العناوين وتطبيعها مباشرةً داخل SQL |
| [`mailwoman/python-starter`](https://github.com/mailwoman/python-starter), [`mailwoman/rust-starter`](https://github.com/mailwoman/rust-starter) | 2 | قوالب بداية لـ Copier و`cargo-generate` تستخدم `mailwoman-client` |
| [`mailwoman/register-validate-action`](https://github.com/mailwoman/register-validate-action) | 1 | إجراء GitHub Action للتحقق من سجلات العناوين وفق ISO 19160-3 دون اتصال ضمن CI |
| `mailwoman/whosonfirst-data-admin-*` | 261 | تفرعات مثبتة لمستودعات الأماكن الإدارية من Who's On First يستخدمها `mailwoman gazetteer build admin` |
| `mailwoman/whosonfirst-data-postalcode-*` | 213 | تفرعات مثبتة لمستودعات الرموز البريدية من Who's On First تُستخدم لبناء طبقات الرموز البريدية |
| `mailwoman/whosonfirst-{sources,properties,placetypes,outcomes,data-deprecated}` | 5 | مستودعات بيانات وصفية للتصنيف والخصائص والمصادر والعناصر المتوقفة من Who's On First |
| [`mailwoman/openaddresses`](https://github.com/mailwoman/openaddresses) | 1 | تفرع لتعريفات مصادر OpenAddresses لاستيعاب سجلات العناوين الوطنية |
| [`mailwoman/basemaps`](https://github.com/mailwoman/basemaps) | 1 | تفرع من Protomaps Basemaps يُستخدم لأنماط خرائط الأساس في Earth وبناء PMTiles |
| [`mailwoman/taginfo-projects`](https://github.com/mailwoman/taginfo-projects), [`mailwoman/awesome-openstreetmap`](https://github.com/mailwoman/awesome-openstreetmap) | 2 | تفرعات لسجلات منظومة OpenStreetMap |

عندما تتضمن بيانات المعجم الجغرافي في Mailwoman أو استجابات OGC API رابط `via` يشير إلى `https://github.com/mailwoman`، فإن هذا الرابط يُعرّف تفرعات Who's On First المثبتة المستضافة هنا.

## أين يوجد Mailwoman أيضاً

- **الموقع الإلكتروني والتوثيق:** [mailwoman.post](https://mailwoman.post)
- **المُرمّز الجغرافي في المتصفح (Earth):** [earth.mailwoman.post](https://earth.mailwoman.post)
- **حزم npm:** [`mailwoman`](https://www.npmjs.com/package/mailwoman) و[`@mailwoman/*`](https://www.npmjs.com/org/mailwoman)
- **الأوزان المُدرّبة مسبقاً ومجموعات البيانات وعرض Space:** [huggingface.co/sister-software](https://huggingface.co/sister-software)
- **مرآة الشفرة المصدرية في الاتحاد الأوروبي:** [gitlab.opencode.de/sister-software/mailwoman](https://gitlab.opencode.de/sister-software/mailwoman)
- **الفهارس والمراجع:** [Interoperable Europe OSS Catalogue](https://interoperable-europe.ec.europa.eu/eu-oss-catalogue/solutions/mailwoman) · [OpenStreetMap Wiki](https://wiki.openstreetmap.org/wiki/Mailwoman)

## الترخيص والناشر

تُطوّر وتصون Mailwoman شركة **Nirrius, LLC، العاملة تجارياً باسم [Sister Software](https://sister.software)**.

البرنامج مُرخّص بترخيص مزدوج بموجب **[AGPL-3.0-only](https://www.gnu.org/licenses/AGPL-3.0.html)** للاستخدام مفتوح المصدر و**ترخيص تجاري** للنشر مغلق المصدر أو المملوك. تواصل مع [hello@sister.software](mailto:hello@sister.software) لاستفسارات الترخيص التجاري أو الهندسة.

</div>
