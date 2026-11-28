# 达人生态 OS 工作台 · 完整封装说明

- 封装日期：2026-11-26
- 源代码版本：git commit `a5250c4`（明文版，分支 aime/1790872456-restore-previous-interface）
- 线上地址：https://596c68bc712c.aime-app.bytedance.net/
- 封装人：Aime（按 杨蕾 要求做全量离线复刻封装）
- 完整性校验：随包附 `MANIFEST.sha256`，逐文件 SHA-256 校验和

---

## 一、这个包里有什么

| 类别 | 内容 | 说明 |
|---|---|---|
| 网站源代码 | `index.html` + 60 个 JS + 44 个 CSS + `echarts.min.js` | 纯原生 HTML/CSS/JS，无构建步骤、无 npm 依赖 |
| 业务数据 | `data/`（rules.json、rules.data.js）、各 `*.data.js`、根目录 data.js/data2.js 等 | 页面渲染所需全部数据，均为本地文件 |
| 记忆与文档 | `memory/`（20 个 md，含 MEMORY.md、ALL.md、五册分库、变更日志）、`docs/`、根目录 PRODUCT.md、AURORA-STYLE.md | 工作台 md 文件全量在内 |
| 图片素材 | `shots/`（9 张运行时引用图 + 历史截图归档）、`assets/` | 全部为本地文件，无外链图片 |
| 数据管线脚本 | `tools/export_rules.py`、`tools/sync_memory.py` | Obsidian 仓库 → 页面数据的导出/同步脚本 |
| 校验文件 | `MANIFEST.sha256` | 包内每个文件的 SHA-256 |

**不含**：`.git/`（95MB 版本历史）、`_qa/`（39MB 自动化测试与截图）、`diag/`（诊断临时目录）。这些不属于运行所需内容。

## 二、如何在任意电脑上跑起来（3 步）

前置条件：电脑上有 Python 3（macOS 自带或 `brew install python`）。

```bash
# 1. 解压（任选一种格式）
unzip creator-ecosystem-console-完整封装-20261126.zip
# 或：tar -xzf creator-ecosystem-console-完整封装-20261126.tar.gz

# 2. 进入目录，启动本地静态服务
cd creator-ecosystem-console
python3 -m http.server 8000

# 3. 浏览器打开
#    工作台首页：http://127.0.0.1:8000/
#    自运行工作流（原 #deck）：http://127.0.0.1:8000/#deck
```

> 不要用 `file://` 直接双击打开：部分浏览器对本地文件有安全限制，路由与数据加载可能异常。用 `http.server` 是官方支持的复刻方式。
> 端口 8000 被占用时换成 `python3 -m http.server 8010` 即可。

## 三、功能完整性与离线边界

封装前已做全量依赖审计：**页面运行零外部 CDN、零外链字体、零外链图片/脚本**，所有渲染资源均在包内。

| 能力 | 离线是否可用 | 说明 |
|---|---|---|
| 全部 28 个视图（驾驶舱/业务工作区/记忆库等） | ✅ 完全可用 | 数据全部来自包内 JS/JSON |
| ECharts 图表、SVG 全景看板、脑图、网络图 | ✅ 完全可用 | echarts.min.js 已本地化 |
| 路由切换、搜索、主题切换、折叠展开 | ✅ 完全可用 | 纯前端能力 |
| 数据明文展示 | ✅ 完全可用 | 本版本为明文版，人员姓名与经营数据按源数据完整展示（2026-11-26 应要求移除脱敏层） |
| 页面内外部资料超链接（飞书 wiki、星图帮助中心等） | ⚠️ 需联网 | 仅点击跳转时需要，不影响页面展示 |
| Obsidian 本地仓库直连（127.0.0.1:27123/27124） | ⚠️ 可选 | 需本机 Obsidian 安装 Local REST API 插件并开启；未开启时自动降级，页面正常、控制台有一条连接拒绝日志，属预期 |
| 反馈/交办接口（fb.js 调用的内网函数服务） | ⚠️ 需公司内网 | 离线时提交反馈会失败，不影响其他功能 |

## 四、数据展示说明（明文版）

- 2026-11-26 应 杨蕾 要求，**已移除此前的脱敏浏览层（mask.js / mask.css）**，页面恢复为上一版本的完整明文展示：人员/达人姓名、机构客户名、经营金额、百分比、计数、图表数值与看板截图均按源数据原样呈现。
- 页面无任何脱敏开关或模糊效果，浏览器 localStorage 中的旧偏好键 `cec.mask` 不会再生效，可忽略。
- **安全提示**：本封装包含完整原始经营数据，仅限本人备份与内网迁移使用，不要直接外发；若日后需要外发版，再单独制作剔除敏感数据的专用构建。

## 五、体积优化说明（压缩至 25MB 以内，功能与展示零损失）

- **运行时引用的 9 张图片、全部源代码、md 与数据文件均原样保留、逐字节未改**，网站功能与页面展示与线上版完全一致。
- 仅对 `shots/` 中**零代码引用的 19 张历史版本截图**（v20/v21 旧版界面留档，网站不加载）做格式转换：
  - 常规 PNG → WebP（质量 85）；两张超 16383px 的超长整页截图 → 渐进 JPEG（质量 82）。
  - 历史截图总体 27.0 MB → 10.7 MB，视觉内容完整保留，详见 `shots/_IMAGE_CONVERSION.md`（含逐文件映射与参数）。
- 封装包解压后约 17 MB，压缩包控制在 25 MB 以内。

## 六、数据更新管线（需要把 Obsidian 最新内容同步进页面时）

```bash
# 1. 从 Obsidian 仓库导出规则/口径数据 → data/rules.json 与 data/rules.data.js
python3 tools/export_rules.py --vault "<你的Obsidian仓库路径>"

# 2. 同步记忆库 → memory/
python3 tools/sync_memory.py --vault "<你的Obsidian仓库路径>" --out memory
```

## 七、复刻验收方法

```bash
# 校验包完整性（解压后在目录内执行）
shasum -a 256 -c MANIFEST.sha256    # macOS
# 或：sha256sum -c MANIFEST.sha256  # Linux
```

封装时已在干净目录解压并实测：28 个视图全部渲染正常、数据与姓名明文完整展示、无脱敏残留元素、9 张运行时图片全部正常加载、控制台无页面错误。

## 八、目录结构速览

```
creator-ecosystem-console/
├── index.html          # 唯一入口
├── os.js/render.js/shell.js   # 路由与装配
├── plain.js/biz.js/hq.js/sys.js/mod.js ...  # 各视图渲染模块（60 个 JS）
├── *.css               # 44 个样式文件（含 v5~v31 版本样式）
├── echarts.min.js      # 本地图表库
├── data/               # 规则/口径导出数据
├── memory/             # 工作台 md 记忆文件（20 个）
├── docs/               # 策略文档
├── shots/              # 本地图片（9 张运行时原图 + 历史截图归档，含 _IMAGE_CONVERSION.md）
├── assets/             # 站点素材
├── tools/              # Python 导出/同步脚本
├── MANIFEST.sha256     # 完整性校验
└── README-封装说明.md   # 本文件
```
