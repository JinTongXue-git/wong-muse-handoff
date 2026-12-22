# Wong 的小说书架 · 交接入口（元信息仓）

你（接手的 Muse）拿到这个仓库链接，说明 Wong 要你恢复/接手他的小说创作系统。
**只看这一个仓就能找到全部东西**：软件源码、书的数据、操作手册都在下面三个仓里，
不需要 Wong 的记忆、不需要聊天记录。读完本文件再动手，不要跳步。

更新：2026-12-22（三仓均为当前版，旧版已覆盖删除）。

## 三个仓库各装什么

| 仓库 | 装什么 | 关键入口 |
|---|---|---|
| `JinTongXue-git/wong-muse-handoff`（本仓，元信息） | 交接说明、当前状态、版本清单 | 本 README、`CURRENT_STATE.md`、`manifest.json` |
| `JinTongXue-git/novel-bookshelf-space`（代码仓） | 小说素材空间的完整源码 | `source/` 是空间源码根；`source/AI-GUIDE.md` 是 AI 操作手册；二进制资产以 `.b64` 文本存，`restore-binaries.py` 还原 |
| `JinTongXue-git/novel-data`（数据仓） | 书架数据 + 《金丹遗府》整书包数据与 198 张照片本体 | `shelf.json` 书架层；`books/jindan-yifu/manifest.json` 整书包清单；`make-book-package.py` 组装可导入 zip |

三仓都是公开仓。账号 `JinTongXue-git`。

## 软件 / 书架 / 书包 树形结构

```
小说素材空间（软件，TypeScript web artifact: React 客户端 + server actions + SQLite + blobs）
└─ 书架（多本书 + 跨书灵感池 + 写作提示词库62条）
   └─ 一本书（自包含：条目、图片登记、世界地图、沙盒地图全绑在书上）
      ├─ 条目 entities: 人物 / 七图鉴(法宝·功法·植物·符箓·丹药·传承·宗门)
      │                 章节正文 / Markdown文档(设定·大纲·伏笔·时间线) / 关系 / 素材 / 审稿 / 发布
      ├─ 图片登记 images: 记录只存编号 image_id，本体在 blobs，登记绑书
      ├─ 世界地图 maps: 相片地图(地点三态/人物位置/章节路线) + 沙盒地图(SVG构图工作台)
      └─ 整书包 package v2: manifest.json + images/分层照片本体，可导出/导入/复制，零交叉
```

核心设计：**软件与数据分离**。软件是空书架，书是自包含数据包；
换一个 Muse 账号、重建一个空间，导入书包就原样恢复。

## 一步步重建（没记忆的 Muse 照做）

1. **拿源码**：克隆/下载代码仓 `novel-bookshelf-space`。
   `python3 restore-binaries.py source` 把 150 个 `.b64` 解码回二进制资产
   （地图底图、地点标记、人物图等 webp/jpg），用 `SOURCE-MANIFEST.json`
   的 sha256 抽查核对。
2. **建空间**：在 Muse 里新建一个 TypeScript web artifact（小说素材空间），
   把代码仓 `source/` 的全部内容原样放进空间目录（`space.json`、`client/`、
   `server/`、`drizzle/`、`package.json` 等都在 source/ 根下）。
   不要带 node_modules/构建产物/数据库——仓里本来就没有。
3. **构建**：按 Muse 空间正常流程构建。构建后是一个空书架
   （或带种子提示词）。先调 `aiGuide` 接口读操作手册，再调 `apiCatalog`
   看全部接口——手册与源码绑定，不靠记忆。
4. **组装书包**：克隆数据仓 `novel-data`，跑
   `python3 make-book-package.py books/jindan-yifu`，得到
   `jindan-yifu-package.zip`（manifest + 198 张照片本体 + 10 张地图快照）。
5. **导入**：在空间书架点「导入书包」选这个 zip；
   或用接口：`putImageBodiesBatch` 批量存照片本体 → `importBookPackage`
   传 manifest（大清单用 `putManifestChunk` 分块）。重复导入不拦截，
   自动编号《金丹遗府》2、3…，每本换新身份、本体独立、零交叉。
6. **书架层**：写作提示词通用 30 条调 `seedWritingPrompts` 种子接口重建
   （或按数据仓 `shelf.json` 的 genericWritingPrompts 导入）；
   《金丹遗府》专用 32 条在源码 `server/src/mergeActions.ts` 合并数据里。
   灵感池当前为空。
7. **对照验证**（必须做，不许只报数量）：`compareBooks` 对照导入书与预期，
   `auditImages` 核图片本体。正确结果：16 章 / 55,299 字 / 条目 182 /
   人物 33 / Markdown 文档 14 / 地图 2 张 51 地点（主世界 43 + 落霞秘境 8）/
   位置点 16 / 图片登记 198 本体 198 缺失 0 / 共用编号 0 / 共享本体 0。
   再打开页面亲眼看：书架封面、人物图、图鉴、世界地图三态、阅读页章节。

## API 使用要点（细节以源码 AI-GUIDE.md / aiGuide 接口为准）

- **查数据省 token 顺序**：`aiGuide` → `apiCatalog` → `listBooks` →
  `getBookOverview(bookId)`（骨架计数）→ `listEntitiesLite` / `searchAtlas`
  （图鉴品阶查询，只回名字简介）→ `getEntity(id)` 单条全文。
  `getBook` 是全量转储，吃 token，少用。**不要把图鉴照片读进上下文。**
- **写条目**：单条 `createEntity` / `updateEntity`（全字段覆盖，改前先
  `getEntity` 读原值）；批量 `bulkUpsertEntities`（≤200，按 bookId+kind+title
  判重、幂等、整批校验）；批量删 `bulkDeleteEntities`；归档隐藏
  `setArchived` / `bulkSetArchived`。章节正文用 `writeChapter`（自动字数、
  改前存版本），每章目标 3200–4000 字。
- **设定/大纲/伏笔/时间线是 Markdown 文档**：kind=`markdown_doc`，
  category=模块中文名，body=含「# 标题」的完整 Markdown，
  data={module, category}。不要用旧 kind 新建。页面打开即所见即所得编辑。
- **地图**：单个地点 `createFeature`/`updateFeature`（部分更新）/`deleteFeature`；
  批量 `bulkCreateFeatures`/`bulkUpdateFeatures`/`bulkDeleteFeatures`；
  整章状态 `writeChapterState`（人物位置+地点三态一次写，章号不得超过已写章数，
  三态只进不退）；连线、人物位置都有批量接口；沙盒元素 `bulkAddSandboxElements`
  （append/replace）/`bulkDeleteSandboxElements`。查可用素材 key 先 `listMapMaterials`。
- **素材归属铁律**（服务端校验，混库整批拒绝）：相片地图只用地点图素材
  （place，透明标记）+ 人物图（figure）；**SVG 构图素材绝不进相片地图**，
  只进沙盒地图；沙盒两种都能摆，元素必须标 material_kind。
- **图片保留档规则**（Wong 定）：不留原图。新图统一 `uploadBookImage`，
  先按分类压缩：封面/地图宽 800 WebP q80，人物/图鉴/素材宽 320 WebP q72。
  AI 生成：`generateImage` 出临时原图 → 压缩登记 → `discardTempImage` 删临时图。
  地图资产 65 份（底图 10 + 地点标记 52 档 + 人物标记 3）登记绑书，透明保 Alpha。
- **整书包**：`exportBookPackage` 出 v2 分层清单；页面导出 zip 多线程打包
  （照片 STORE 直存、文本轻压缩）；导入 `checkBookPackageImport` 判重 +
  `importBookPackage`（new 编号新书 / overwrite 覆盖 / copy 另存）；
  复制 `duplicateBook`；验收 `compareBooks`。所有书共用同一套管线。
- **删除**：`deleteBook` / `deleteEntity` / `deleteFeature` 等，不存在会明确报错；
  批量删除有对应 bulk 接口。删原书《金丹遗府》前必须先确认——它是命根子。

## 当前状态（2026-12-22）

见 `CURRENT_STATE.md`。一句话：书架 2 本（原书《金丹遗府》+ 用户导入验收副本
《金丹遗府2》，副本不入仓）；原书 16 章待 Wong 审稿，审完写第二卷《落霞秘境》8 章。

## 已知限制

- GitHub 快照推送只能传 UTF-8 文本：二进制（源码资产、照片本体）以 `.b64`
  文本入仓，解码还原，sha256/字节数可核对。
- 空间服务端 `getImageBody` 取本体字节目前不可用（blob URL 为相对路径）；
  取本体走页面导出书包 zip，或按 manifest 的 blobKey 从 blob 存储复制。
- manifest 里 images[].contentHash 不是本体 sha256，不要拿它验本体；
  用字节数 + 解码后图片有效性 + auditImages 验证。
- package.json 里部分依赖是本机 file: 路径（Muse 空间依赖包），
  在 Muse 空间环境外直接 bun install 会失败——重建走 Muse 空间流程。
- 番茄小说未发布、未签约；实名状态待 Wong 确认同一账号；AI 参与声明须如实填。

## 维护规则（以后每次改动都照做）

1. 空间代码有变化：先更新本仓（README/CURRENT_STATE/manifest），
   再把新源码覆盖进代码仓；接口/数据模型变化同步改源码 `AI-GUIDE.md`、
   `server/src/aiActions.ts` 指南正文、`actions.ts` 的 API_CATALOG，三处不漂移。
2. 书数据有变化：重新导出书包覆盖数据仓（manifest + 照片本体 .b64 + shelf.json）。
3. 覆盖后读回验证（commit SHA、关键文件、对照数字），不要只报「已上传」。
