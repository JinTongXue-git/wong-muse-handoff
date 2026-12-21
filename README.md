# 交接入口（新 AI 先读这里）

你是接手 Wong 小说书架的新 AI。不要凭文字描述重建界面——源码在仓库里，原样拿回去用。

## 三个仓库

| 仓库 | 内容 |
|---|---|
| `wong-muse-handoff`（本仓） | 交接说明、当前状态、版本清单 |
| `novel-bookshelf-space` | 书架空间完整原样源码 `source/`（36 文件）+ 源码清单 |
| `novel-data` | 真实数据：书架层 + 每本书数据包 + 可直接导入的组装包 |

## 重建书架空间（像素级）

1. 克隆 `novel-bookshelf-space`，取 `source/` 全部文件。
2. 新建一个同类 TS 全栈空间（空的即可）。
3. 把 `source/` 的文件树原样放回新空间的源码位置，覆盖同名文件：`client/`、`server/`、`drizzle/`、`space.json`、`package.json`、`bun.lock`、`bunfig.toml`、`tsconfig.base.json`。空间构建程序能直接读写自己的源码树，用它逐文件复制并核对字节数（清单在文件仓 `SOURCE-MANIFEST.txt`），不要改写、不要摘要、不要「优化」。
4. 重新构建。界面、动作、数据模型与原空间完全一致——这就是像素级，因为是同一份代码。
5. 从 `novel-data` 取 `import-packages/shelf-package.json` 用 `importShelf` 导入，再取 `import-packages/jindan-yifu-package.json` 用 `importBookPackage` 导入。源码相同，包格式原生兼容，不需要格式适配。
6. 核对：书名、bookUuid、entities/maps/地点数量与数据仓 manifest 一致；桌面与手机各截图与原空间对照。

## 维护规矩

- 改空间前先在本仓登记意图；改完把新源码重新导出、覆盖文件仓 `source/` 并更新清单；数据变了同步数据仓；最后在本仓 `CURRENT_STATE.md` 记录版本与 commit。
- 数据只进数据仓，代码只进文件仓，说明只进本仓。书是数据项：整本导出/导入/删除，不写死进代码。
- 仓库保持私有。凭证永不入仓。

当前状态见 `CURRENT_STATE.md`，版本关系见 `manifest.json`。
