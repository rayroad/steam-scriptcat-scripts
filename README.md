# steam-scriptcat-scripts

Steam 系列的**用户脚本发布仓库**（ScriptCat / Tampermonkey / GreasyFork 通用格式）。

每个子目录对应一个脚本，目录内是可直接安装的 `.user.js`（或 `.js`）文件、说明文档与图标截图。
版本号只存在于脚本头部的 `@version`，文件名不携带版本号。

- **许可**：仓库默认 MIT；个别脚本头部标注了不同的 `@license`（如 `steam 家庭库游戏分析` 为 GPLv3），**以脚本头部为准**。
- **外部依赖**：部分脚本通过 `@require` / `@resource` 引用共享库与数据（托管在 `steamplus-kit/steam-namespace` 与 ScriptCat 库区）。安装后若提示缺少库，请确认脚本管理器允许加载外部 `@require`。

---

## 安装

**方式一（推荐）：脚本管理器直接安装**

把下表里的「安装」链接拖进浏览器，或在 ScriptCat / Tampermonkey 里粘贴链接安装。

**方式二：手动**

下载对应的 `.user.js` 文件，在脚本管理器里新建脚本并粘贴内容。

---

## 脚本清单

### Steam 商店 · 账户 · 资产

| 脚本 | 版本 | 作用 | 安装 |
|---|---|---|---|
| [Steam 评测编辑器](steam-recommend-editor/steam-recommend-editor.js) | 1.0.2 | 评测框 BBCode 工具栏、实时预览、Markdown 导出、草稿保护 | [安装](steam-recommend-editor/steam-recommend-editor.js) |
| [Steam 免费入库助手](steam-free-library-helper/steam-free-library-helper.js) | 3.0.0 | 清单同步、分类、核验、分批领取（面板内完成） | [安装](steam-free-library-helper/steam-free-library-helper.js) |
| [Steam 免费入库助手 · 后台任务](steam-free-library-helper/steam-free-library-backtask.js) | 2.2.4 | 上一条的后台模块（`@background`，面板关闭后继续执行） | [安装](steam-free-library-helper/steam-free-library-backtask.js) |
| [Steam 个人日历折扣分析](steam-personal-calendar/Steam-Personal-Calendar.user.js) | 1.17.0 | 个人日历折扣、史低与风险分析 | [安装](steam-personal-calendar/Steam-Personal-Calendar.user.js) |
| [Steam 许可分类器](steam-account-history/Steam-License-Classifier/Steam-License-Classifier.user.js) | 2.6.3 | 账户许可证来源分类与统计 | [安装](steam-account-history/Steam-License-Classifier/Steam-License-Classifier.user.js) |
| [Steam 消费历史分类器](steam-account-history/Steam-Spending-History-Classifier/Steam-Spending-History-Classifier.user.js) | 2.5.3 | 消费历史分类与复盘 | [安装](steam-account-history/Steam-Spending-History-Classifier/Steam-Spending-History-Classifier.user.js) |
| [Steam 积分商店增强](steam-points-shop-enhancer/steam-points-shop-enhancer.user.js) | 2.8.0 | 点数商店排序、徽标、分类消费 | [安装](steam-points-shop-enhancer/steam-points-shop-enhancer.user.js) |
| [Steam 购物车增强](steam-cart-enhanced/steam-cart-enhanced.user.js) | 1.10.0 | 购物车拆单、比价与到手价核算 | [安装](steam-cart-enhanced/steam-cart-enhanced.user.js) |
| [Steam 退款雷达](steam-refund-radar/steam-refund-radar.user.js) | 0.2.1 | 账户历史页可退购买倒计时（14 天 / 2 小时窗口） | [安装](steam-refund-radar/steam-refund-radar.user.js) |
| [Steam 年度回顾仪表板](steam-replay-dashboard/steam-replay-dashboard.user.js) | 1.7.0 | 年度回顾数据看板 | [安装](steam-replay-dashboard/steam-replay-dashboard.user.js) |
| [Steam 指南编辑器](steam-guide-editor/steam-guide-editor.user.js) | 1.1.3 | 指南章节 BBCode 工具栏、预览、传图、草稿恢复 | [安装](steam-guide-editor/steam-guide-editor.user.js) |
| [一键下载 Steam 云存档（增强版）](steam-account-cloud/steam-account-cloud-save.user.js) | 1.2.0 | 并发下载云存档、重试、ZIP + CSV 清单 | [安装](steam-account-cloud/steam-account-cloud-save.user.js) |

### Steam 社区 · 社交 · 库存

| 脚本 | 版本 | 作用 | 安装 |
|---|---|---|---|
| [Steam 游戏库收藏分析](steam-game-library-viewer/steam-game-library-viewer.user.js) | 2.62.1 | 游戏库浮窗：时长、成就、价格、在线趋势多标签 | [安装](steam-game-library-viewer/steam-game-library-viewer.user.js) |
| [steam 家庭库游戏分析](steam-family-analysis/steam-family-game-analysis.user.js) | 2.44.0 | 家庭组共享库分析、成员评分、借用与愿望单高亮 | [安装](steam-family-analysis/steam-family-game-analysis.user.js) |
| [Steam 好友管理器](steam-friend-manager/steam-friend-manager.user.js) | 1.6.7 | 好友分组、精选/系列/绝版数据、Humble Choice 看板 | [安装](steam-friend-manager/steam-friend-manager.user.js) |
| [Steam 好友动态与社交中心](steam-social-nexus/steam-social-nexus.user.js) | 4.44.0 | 好友动态流与社交中心 | [安装](steam-social-nexus/steam-social-nexus.user.js) |
| [Steam 个人主页美化增强](steam-profile-beautifier/steam-profile-beautifier.user.js) | 1.24.0 | SteamID 卡、头部徽章、好友 Top20、自定义游戏展柜、热力图 | [安装](steam-profile-beautifier/steam-profile-beautifier.user.js) |
| [Steam 徽章分析增强](steam-badge-atlas/steam-badges-card-view.user.js) | 1.35.3 | 徽章墙、卡牌行情、交易与收藏辅助 | [安装](steam-badge-atlas/steam-badges-card-view.user.js) |
| [Steam 创意工坊增强](steam-workshop-enhancer/steam-workshop-enhancer.user.js) | 1.8.3 | 创意工坊订阅、下载、美术资源增强 | [安装](steam-workshop-enhancer/steam-workshop-enhancer.user.js) |
| [Steam 愿望单分析增强](steam-wishlist-exporter/Steam-Wishlist-Sidebar.user.js) | 1.19.1 | 愿望单侧边栏：折扣、史低、区域比价 | [安装](steam-wishlist-exporter/Steam-Wishlist-Sidebar.user.js) |
| [Steam 愿望单导出器](steam-wishlist-exporter/wishlist-exporter/Steam-Wishlist-Exporter.user.js) | 2.2.26 | 愿望单清单导出（CSV / JSON）与决策卡片 | [安装](steam-wishlist-exporter/wishlist-exporter/Steam-Wishlist-Exporter.user.js) |
| [Steam 社区市场增强](steam-market-enhancer/steam-market-enhancer.user.js) | 3.10.4 | 上架汇总、超价/低价检测、批量改价重挂、批量下架 | [安装](steam-market-enhancer/steam-market-enhancer.user.js) |
| [Steam 展柜上传器](steam-showcase-uploader/steam-showcase-uploader.user.js) | 0.2.2 | 批量上传展柜素材（走 Steam Chat 客户端通道，免 F12） | [安装](steam-showcase-uploader/steam-showcase-uploader.user.js) |
| [Steam 收藏夹管理器](steam-client-helper/steam-local-clients/steam-collection-manager/steam-collection-manager.user.js) | 1.0.1 | 官方收藏夹的读取与写入（需自建 Hub 服务） | [安装](steam-client-helper/steam-local-clients/steam-collection-manager/steam-collection-manager.user.js) |
| [Steam 笔记管理器](steam-client-helper/steam-local-clients/steam-notes-manager/steam-notes-manager.user.js) | 1.0.1 | 游戏笔记的读取、检索与编辑（需自建 Hub 服务） | [安装](steam-client-helper/steam-local-clients/steam-notes-manager/steam-notes-manager.user.js) |
| [Steam AI Agent 对话智能体](steam-ai-agent/steam-ai-agent.user.js) | 2.2.0 | 商店/社区侧边栏 AI 问答（自备模型 API Key） | [安装](steam-ai-agent/steam-ai-agent.user.js) |
| [Steam 库存管理增强](better-see-inventory/better-see-inventory.user.js) | 1.2.2 | 延续SEE操作习惯，优化库存管理交互，物品聚合管理 | [安装](better-see-inventory/better-see-inventory.user.js) |
| [Steam 市场挂单聚合与批量管理](steam-market-listings-group/steam-market-listings-group.user.js) | 3.2.9 | 增强 Steam 挂单详情与当前出售挂单页，支持聚合筛选、批量下架与重新上架 | [安装](steam-market-listings-group/steam-market-listings-group.user.js) |
| [Steam 免费入库助手](steam-free-library/steam-free-library.user.js) | 3.0.0 | 同步社区或steamDB数据，批量领取免费游戏与相关应用 | [安装](steam-free-library/steam-free-library.user.js) |
| [愿望单筛选与批量移除](steam-wishlist-helper/steam-wishlist-helper.user.js) | 1.0.1 | 为 Steam 愿望单添加关键词、添加日期区间筛选与批量移除 | [安装](steam-wishlist-helper/steam-wishlist-helper.user.js) |

### 其他游戏平台

| 脚本 | 版本 | 作用 | 安装 |
|---|---|---|---|
| [Epic 平台增强](game-plant-export-script/epic-platform-enhancer/epic-platform-enhancer.user.js) | 1.4.0 | Epic 库存聚合、免游戏记录与导出 | [安装](game-plant-export-script/epic-platform-enhancer/epic-platform-enhancer.user.js) |
| [EA 平台增强](game-plant-export-script/ea-platform-enhancer/ea-platform-enhancer.user.js) | 1.1.0 | EA App 库存分析：原生/关联拆分、时长排行 | [安装](game-plant-export-script/ea-platform-enhancer/ea-platform-enhancer.user.js) |
| [GOG 平台增强](game-plant-export-script/gog-platform-enhancer/gog-platform-enhancer.user.js) | 1.1.0 | 免费雷达、库存分析与导出 | [安装](game-plant-export-script/gog-platform-enhancer/gog-platform-enhancer.user.js) |
| [Ubisoft 平台增强](game-plant-export-script/ubisoft-platform-enhancer/ubisoft-platform-enhancer.user.js) | 1.1.0 | Ubisoft Connect 库存分析与系列聚类 | [安装](game-plant-export-script/ubisoft-platform-enhancer/ubisoft-platform-enhancer.user.js) |
| [杉果平台增强](game-plant-export-script/sonkwo-platform-enhancer/sonkwo-platform-enhancer.user.js) | 0.1.0 | 特惠雷达（对比 Steam 国区史低）、订单导出 | [安装](game-plant-export-script/sonkwo-platform-enhancer/sonkwo-platform-enhancer.user.js) |

### 其他站点

| 脚本 | 版本 | 作用 | 安装 |
|---|---|---|---|
| [GitHub 增强套件](github-enhancer-scripts/github-plus-enhancer.user.js) | 0.3.2 | 界面汉化（含组织设置）、个人主页美化与增强 | [安装](github-enhancer-scripts/github-plus-enhancer.user.js) |
| [Nexus Mods 增强](nexusmods-enhancer/nexusmods-enhancer.user.js) | 1.6.0 | 模组搜索、下载与收藏增强 | [安装](nexusmods-enhancer/nexusmods-enhancer.user.js) |
| [Steamdb 增强](steamdb-freepackages-enhancer/steamdb-freepackages-sorter.user.js) | 1.1.2 | SteamDB 免费包排序与筛选 | [安装](steamdb-freepackages-enhancer/steamdb-freepackages-sorter.user.js) |

---

## 第三方脚本归档（third-party/）

以下脚本由**原作者独立维护**，本仓库只做归档、保留原始作者标记，脚本文件与来源版本**逐字节一致**；
更新走原作者渠道（脚本自带 `@updateURL` / `@downloadURL`）。

| 作者 | 脚本 | 版本 | 许可 | 来源 | 归档副本 |
|---|---|---|---|---|---|
| RayRoad | Steam Market Listings Group | 3.2.9 | MIT | Greasyfork 590179 | [脚本](third-party/steam-market-listings-group/steam-market-listings-group.user.js) |
| RayRoad | Better_SEE_Inventory | 1.2.2 | MIT | [ScriptCat 9905](https://scriptcat.org/zh-CN/script-show-page/9905) | [脚本](third-party/Better_SEE_Inventory/Better_SEE_Inventory.user.js) |
| beerlee | Steam Registerkey Enhancer | 1.1.3 | MIT | [GitHub beerleexc](https://github.com/beerleexc/Steam-Registerkey-Enhancer) | [脚本](third-party/Steam-Registerkey-Enhancer/Steam-Registerkey-Enhancer.js) |
| Jerre Jiang | Steam 游戏库标签筛选 | 1.3.0 | MIT | [GitHub datou1996](https://github.com/datou1996/steam-tag-filter) | [脚本](third-party/steam-tag-filter/steam-tag-filter.js) |

详见 [third-party/README.md](third-party/README.md)。

---

## 目录结构

```
steam-scriptcat-scripts/
├── README.md                   本文件（脚本清单与安装说明）
├── LICENSE                     MIT
├── steam-<name>/               一个脚本一个目录
│   ├── <name>.user.js          脚本本体（版本只在 @version 里）
│   ├── README.md               该脚本的详细说明（部分脚本有）
│   ├── docs/                   该脚本的设计文档
│   └── assets/ · market/       图标、截图与商店素材
├── game-plant-export-script/   多平台增强脚本集合
│   └── <platform>-enhancer/
└── third-party/                第三方脚本归档（他人创作，保留原作者标记，不接管维护）
    ├── Better_SEE_Inventory/             RayRoad · ScriptCat 9905
    ├── steam-market-listings-group/       RayRoad · Greasyfork 590179
    ├── Steam-Registerkey-Enhancer/        beerlee · GitHub beerleexc
    └── steam-tag-filter/                  Jerre Jiang · GitHub datou1996
```

---

## 使用说明与已知限制

- **需要自建 Hub 服务的脚本**：`Steam 收藏夹管理器` 与 `Steam 笔记管理器` 依赖你自己的本地 Hub 服务读写 Steam 客户端本地文件（浏览器访问不到本机文件）。脚本不内置 Hub 服务器地址，可在脚本设置里填写你自己的 Hub 地址。本地构建/打包时也可通过环境变量 `HUB_URL` 注入默认地址（打包环境读 `process.env.HUB_URL`，或将脚本中的 `__HUB_DEFAULT_BASE_URL__` 替换为该环境变量的值），公开源码中不含服务器地址。
- **需要 API Key 的脚本**：`Steam 好友管理器`、`Steam AI Agent` 等会在设置面板里引导申请 Steam Web API Key；Key 只存本地，不上传。
- **需要模型 API Key 的脚本**：`Steam AI Agent` 支持 DeepSeek / 智谱 / 通义 / MiniMax 等多家服务，Key 存本地存储。
- **第三方脚本**归档在 `third-party/`（他人创作，保留原作者标记，文件与来源版本逐字节一致），更新与问题反馈走原作者渠道。
- `@require` 的共享库托管在 `steamplus-kit/steam-namespace`，数据文件（如绝版清单、Humble Choice、年度数据）同样从该仓库经 CDN 分发。

## 反馈与问题

请在本仓库提 [Issue](https://github.com/steamplus-kit/steam-scriptcat-scripts/issues)。

## License

MIT — 详见 [LICENSE](LICENSE)。少数脚本头部标注了其他许可（GPLv3 等），以脚本头部 `@license` 为准。
