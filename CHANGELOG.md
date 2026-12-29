# Changelog — dsh-opensheet-sidebar

## 2.0.3 (2026-12-29)

**0.4.0-rc.1 认证闸声明面更新（`<0.5.0-0`）。**

- `engines.dsh`、`dsh.plugin.json` 与 `@deepseek-ai/dsh-client-locale` peer 上界从 `<0.4.0-0` 抬到 `<0.5.0-0`；无业务代码改动。

## 2.0.2 (2026-12-13)

**三个 0.3 换血面全清，声明抬到 0.3.0-rc.1。**

- 三问实测：无 useAnchoredPosition 命中、无包根 / /client 导入、无 Session 构造 / exec.parent / sessionActivities 命中。
- engines.dsh、client-locale 等 peer 与 dsh.plugin.json 各 1 处抬到 <0.4.0-0。

## 2.0.1

- 设置面新增 star 快车道行（单源 _tools/star-row 生成，10 语；GitHub 单色图标 + 仓库直达链接 + 一句工程话术，整行可点，无弹窗无打断）。
- 发布后顺带修正 latest 线标签滞留（1.0.1→本版）。

## 2026-10-01 — ⛔ 停维（最终交付）

### Deprecated

- **项目停止维护**：DSH 宿主较新版本已内置 office/表格文件的侧栏预览，本插件不再单独维护、不再发版（含 npm），不参与后续宿主版本线适配。已发布版本仍可安装使用；0.1.x 宿主请使用冻结分支 `compat/0.1.7` / `compat/0.1.5` 的对应版本。

### Added

- i18n 收尾（最终交付）：运行时词典新增 ja/ko、补齐至 9 语言（zh/en/ja/ko/fr/de/it/ru/es），词典注册加 try/catch 硬化；新增 `locale/*.json` 九语言插件元数据（`meta.title` / `meta.description`）与 `./locale/*.json` exports、`locale` files 声明；`lib/` 产物同步重建。

## 2.0.0 — 2026-09-29

### Changed

- **宿主线换代到 DSH 0.2.0**（`main`，自 `compat/0.2.0` 升格）：`engines.dsh` 与 `@deepseek-ai/dsh-client-locale` peer 从 `>=0.1.5-rc.1 <0.2.0-0` 换到 `>=0.2.0-rc.1 <0.2.1-0`（rc 窗口锁线，0.2.1 起重新评估）。纯元数据适配——消费面全部是 `ctx.get(...)` 纯 caller（自带本地接口定义），0.2.0-rc.1 对 0.1.7 插件 API 完全兼容，零代码修改。0.1.x 线（0.1.5/0.1.7）由冻结分支 `compat/0.1.7` / `compat/0.1.5`（≤1.0.1）继续服务。
- 依赖树按新线刷新，lockfile 重新生成。
- **顺带清偿 manifest 漂移**：`dsh.plugin.json` 的 version 一直停在 1.0.0（1.0.1 只改了 package.json），本次与 `package.json` 一并拉齐到 2.0.0，engines 两处同范围。

### 文档（2026-09-29 — 未重新发版）

- 分支结构归位：`main` 升格为 0.2.0 线（自 `compat/0.2.0`）；0.1.x 宿主线由冻结分支 `compat/0.1.7` / `compat/0.1.5` 服务。npm 映射不变：`dsh-0.2.0` → 本线，`dsh-0.1.7` / `dsh-0.1.5` → 0.1.x 线。
- 安装（本线）：`dsh plugin --profile <profile> add dsh-opensheet-sidebar@dsh-0.2.0`。
- README 增补德/法/俄/西/意五语安装与兼容性速览。

## 1.0.1 — 2026-09-25

熔断去重：一个维度被触发时只出一条警告。1.0.0 的重复告警是行数上限与预览预算各推了一条 `rows` 警告造成的。

> **发布记录（2026-09-25）**：npm `dsh-opensheet-sidebar@1.0.1`，dist-tags `latest` + `dsh-0.1.5`；49 files / 98.8 kB，tarball shasum `1862528750612980122ffc3d31f31eb05eb1bf7d`。

### Fixed

- **同一维度不再重复告警**：行数上限与预览预算现在共用一个标志位，`finalize()` 回填 `found`，于是单行同时携带 kept/limit/found，而不是渲染两条近乎相同的横幅。新增断言：**每个原因恰好一条警告**。
- **宣布 `repository` 字段**，指向 `drscrewdriver/dsh-opensheet-sidebar`。收录列表只在已发布包指回仓库时才把 npm 包与仓库关联；1.0.0 缺这个字段，因此两者此前没有关联。

### Added

- **真实 xlsx 夹具集**（`scripts/make-xlsx-fixtures.py`，固定随机种子）：openpyxl 产出六个真实工作簿，每个只触发一条熔断路径；`scripts/report-fixtures.mjs` 用**插件自己的读取器**跑一遍并打印所读结果。正是它暴露了这条重复告警，也覆盖了合成 zip 夹具无法覆盖的自定义日期格式路径（真实 openpyxl 输出 → 2026-01-08）。

### Tests

- 25 项断言（14 csv + 11 xlsx），退出码 0；夹具报告显示每个文件恰好一条警告。

## 1.0.0 — 2026-09-22

**包身份改名：`dsh-csv-sidebar` → `dsh-opensheet-sidebar`。** 功能与 0.3.0 完全相同，不改行为，只换身份与显示名。

> **发布记录（2026-09-22）**：npm `dsh-opensheet-sidebar@1.0.0`，dist-tags `latest` + `dsh-0.1.5`；49 files / 97.2 kB，tarball shasum `88b7fed194c15cd6cd59c1d87e69ae9e8503b5aa`。发布后从 registry 回拉 tarball 复验：`lib/client.js` 与仓库构建逐字节一致（`43CF34FDCB65…`），bundle 内模块 id = `dsh-opensheet-sidebar`。profile 已由 `github:` 钉版迁至该 npm 版本（spec 落盘为精确值 `1.0.0`）。

名字是双关：**Open**（打开）＋ **Open**（开放标准）—— 一个词覆盖"打开表格"与"用不依赖专有库的方式读表格"两层意思。双关只活在名字里，功能字段仍严格字面（`exts` 只填真实后缀）。

> 命名过程留痕：先落成复数 `opensheets`，发布前 1 分钟内修正为单数 `opensheet`（专有名词单数更像品牌，且与 OpenDocument 一系的联想更强）。此条目描述的是最终身份。

### Changed

- 包名 / 仓库名 / `dsh.plugin.json#id` / `cordis.patch.yml` 的 row id+name → `dsh-opensheet-sidebar`。**这几处必须同步**：客户端模块 id 由 `package.json#name` 派生，而行的 `name:` 是 client-modules 定位包清单的依据，漏一处 = 宿主行在、客户端半边静默不加载（即 0.1.0 那类故障）。
- 前缀型 id 一并改名：`TAB_ID` / `VIEWER_ID` / `XLSX_VIEWER_ID` / 样式标签 id / locale 命名空间。
- 侧栏 tab 显示名 `CSV` → `Sheets`（zh：`表格`）。预览器标题保持描述性（`CSV table` / `Spreadsheet table`）——按文件类型说清是什么，而不是套产品名。
- 版本跨到 1.0.0：对消费者而言这是破坏性变更（包身份变了），不是小版本。

### Migration（旧身份 → 新身份）

1. `dsh plugin --profile <p> add github:drscrewdriver/dsh-opensheet-sidebar#<sha>`
2. `dsh plugin --profile <p> remove dsh-csv-sidebar` —— `reconcilePlugins` 会自动把旧名字从 `dsh.profile.bundles` 摘掉
3. 把 profile `cordis.patch.yml` 里那条 `- id: dsh-csv-sidebar` 换成新 id（针对不存在 id 的补丁是静默空操作，留着只会误导后来者）
4. 重启宿主一次

> 副作用：better-sidebar 的启用/禁用开关以 `tabsEnabled[<id>]` 为键，id 变了 → 用户先前的开关回到默认。旧仓库 `drscrewdriver/dsh-csv-sidebar` 保留但不再被引用。

## 0.3.0 — 2026-09-22

xlsx 支持（含**工作表切换**）。零依赖：zip 解压走浏览器原生 `DecompressionStream('deflate-raw')`，XML 用针对性扫描而非通用解析器。

### Added

- **工作簿预览器**：`.xlsx` / `.xlsm` 以表格打开，顶部一排 sheet 标签可切换；隐藏工作表（`state="hidden"`）在标签上弱化，默认自动打开第一个可见表。
- **xlsx 读取器**（`src/client/xlsx.ts`）：zip 中央目录解析（正确处理 data-descriptor 场合，尺寸只信中央目录）→ `xl/workbook.xml` 表清单 → `_rels` rId→part → `sharedStrings.xml`（富文本 run 拼接）→ `styles.xml`（`cellXfs` → numFmtId → 日期识别）→ 按需解压单个 `worksheets/sheetN.xml`。
- **单元格处理**：共享字符串 / 内联字符串 / 公式缓存值（`t="str"`）/ 布尔 / 错误值 / 数字；按 `r="C3"` 还原**列空洞**（缺列不会把后一列左移）；日期序列号按 1900/1904 纪元转成可读日期。
- **两道容器闸门**（此前的大小闸门对 zip 等于没有防护）：
  - **声明的解压体积**先于任何解压动作核对（zip 头可伪造，所以这是确定性前置拒绝）；
  - **流式解压字节预算**兜底，边解压边计数，越界即 `cancel()`。
  一个工作表单独超限只挡这个表，兄弟表照常可读。
- 新增警告文案 `inflated-bytes` / `sheet-bytes` / `container-error`（zh/en）。
- **测试**：`tests/xlsx.test.mjs` 现场构造真实 zip 夹具（含 CRC32 与正确的中央目录）——表清单与隐藏标记、共享字符串、日期单元格、列空洞、跨表切换、伪造体积的 zip 炸弹、非 zip 输入；11 项断言，退出码 0/1。

### Fixed

- **警告占位符不再裸露**：预览预算耗尽（第 201 行）时警告在 `found` 未知的情况下生成，界面直接显示 `共至少 {found} 行`。现在 `finalize()` 回填实际统计行数。
- 新增**占位符完整性门禁**（两个测试套件各一份）：遍历各维度真实产生的警告，断言 zh/en 模板里每个 `{name}` 都能在 detail 中找到，否则红灯。这类 bug 不会再靠肉眼发现。

### Changed

- 熔断配置新增两个阈值：`maxInflatedBytes`（默认 64 MB）、`maxSheetBytes`（默认 32 MB）。
- 状态栏：工作簿显示工作表名标签，不再误显示「分隔符」。
- xlsx 查看器走 `fetchStrategy: 'custom'` + 宿主 `/sidebar/file` 路由取原始字节（`fsRead` 对二进制只回 `head`，无法用于解析）；工作区路径围栏仍在宿主侧。

### Not supported (yet)

- `.xls`（Excel 97-2003 BIFF8）与 WPS 旧格式 `.et` / `.wps` / `.dps`：同属 OLE2 复合文档，零依赖实现成本高（需自建 CFB + BIFF 解析）。要覆盖就得引入 SheetJS（~1 MB，且 npm 上版本停更），与零依赖准则冲突 —— 待单独评估。

## 0.2.0 — 2026-09-22

标准格式重写。0.1.0 的客户端半边不符合 DSH 客户端模块契约，装进 profile 后**不会被加载**（无报错、无条目），本版按 plugin-framework 标准重做集成层。

### Fixed（集成层，全部是「不显示」的根因）

- 客户端产物改为 `window.__ModuleLoader__.load({ id, factory })` 的 CJS 闭包，工厂导出 `apply` + `inject`（此前是 ES module + `activate()`，模块表直接丢弃）。
- 注册接缝从 `ctx.sessionProjections` 改为 `ctx.betterSidebar.registerFileViewer / registerTab`（前者是宿主侧投影注册表，不是侧栏 UI 接缝）。
- 新增声明式 `inject = ['betterSidebar', 'locale']`：cordis 等两个服务就绪后才 apply，注册顺序不再影响结果。
- 所有安装项改走 `ctx.effect(fn, label)`，HMR / 禁用时由 disposer 回收（样式标签、字典、两个描述符）。
- 补齐元数据：`package.json#dsh.bundle.patch` + `dsh.client.platform/inject`、`exports` / `files` 清单、`screenshots.json`、`assets/`、`tsconfig*.json`。
- peer 上限统一为 `<0.2.0-0`，避开 semver 预发布比较陷阱；`dsh-better-sidebar` / `react` 标 optional。

### Added

- **文件预览器接缝**：`.csv/.tsv/.psv`（priority 50、`fetchStrategy: 'fsRead'`）纳入 GUI 的「文件预览」清单，可在 Side 卡设置里开关；宿主负责读取，路径围栏留在宿主侧。
- **构建期加载门禁**：用 `node:vm` + 桩 `window.__ModuleLoader__` 真加载产物，断言 `id`、`factory()` 的 `apply`/`inject`，并拒绝 Node 内置模块请求。
- **12 项核心断言**（`npm test`，退出码 0/1）：RFC 4180 引用与转义、分隔符嗅探、四维熔断、宿主截断标记、空行与空文档。
- 自有 i18n 命名空间 `dsh-csv-sidebar`（zh/en），`locale` 缺席时回退内置英文字典。
- `--dsw-alias-*` 语义 token 样式（不再依赖不存在的 `--border-color` 等变量）。

### Changed

- **零运行时依赖**：移除 PapaParse，改用本地引用感知扫描器（RFC 4180，支持跨行字段）；bundle 只 externals React（43 KB）。
- 构建从 Vite 换成 esbuild 双入口（`lib/index.mjs` + `lib/client.js`），并补 tsc 类型声明。
- 熔断语义收紧：`previewRows` 预算耗尽时**显式升级为 `rows` 警告**（不再静默只显示前 200 行）；`finalize()` 的双 `OK` 分支合并。
- 源码按标准结构移入 `src/client/`；宿主半独立为 `src/index.ts`。

### Removed

- `vite.config.ts`、`papaparse` 依赖、旧扁平 `src/*.tsx` 组件、指向 `./lib/client.js` 的错误 `main` 字段写法。

## 0.1.0 — 2026-09-22

首个原型：`npm run dev` 的 `demo.html` 验证了表格交互与四维熔断的观感，随后包装为插件。**该版本的插件封装不会在 DSH 中加载**（见 0.2.0 Fixed）。
