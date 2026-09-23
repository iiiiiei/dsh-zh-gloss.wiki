# dsh-zh-gloss · Wiki 单页

> DeepSeek Harness Web UI 中文汉化释义插件——完整文档。仓库：https://github.com/iiiiiei/dsh-zh-gloss
> 插件包名 `dsh-l10n-zh`（Loader id `l10n-zh`），仓库与插件 id 的命名解耦见 README。

## 目录

| 章节 | 内容 |
|---|---|
| [01 · 一键安装](#01--一键安装) | 三步装好，两分钟见效 |
| [02 · 使用指南](#02--使用指南) | 应用内开关 · 插件注释 · 词典热更新 · 覆盖范围 |
| [03 · 架构与原理](#03--架构与原理) | 官方 i18n 机制 · 双层翻译 · 可逆性保证 |
| [04 · 构建与发版](#04--构建与发版) | 目录结构 · 测试矩阵 · 开发循环 |
| [05 · 更新机制](#05--更新机制) | 官方 dsh 升级后的三道防线与标准流程 |
| [06 · 安全与风险](#06--安全与风险) | 代码触面 · 攻击面分析 · 信任边界 |
| [07 · 体检命令](#07--体检命令) | Doctor：/status 判读 · 快速故障对照 |
| [08 · 常见问题](#08--常见问题) | FAQ |
| [09 · 版本历史](#09--版本历史) | Changelog v0.1.0 → v0.4.12 |

---

## 01-一键安装

> 本章面向使用者：从拿到本仓库到 Web UI 出现中文，全程约 2 分钟。
> 开发者贡献流程见 [04-构建与发版](#04--构建与发版)。

## 前置条件

| 依赖 | 要求 | 检查命令 |
|---|---|---|
| dsh | `@deepseek-ai/dsh@0.1.7-rc.1`（npx 形态） | `ls ~/.npm/_npx/*/node_modules/@deepseek-ai/dsh/package.json` |
| Node.js | ≥ 20（dsh 自身要求） | `node -v` |
| DSH home | `~/.dsh` 已初始化（启动过一次 dsh） | `ls ~/.dsh/profiles` |

## 三步安装

### 第 1 步 · 拿到插件目录

```bash
git clone https://github.com/iiiiiei/dsh-zh-gloss.git
cd l10n-zh
bash scripts/pack.sh        # 语法校验 + 词典校验 + 141 项自测 + 打包
# 产物：dist/dsh-l10n-zh/
```

> [!TIP]
> 不想 clone 也可以直接下载 [Releases](https://github.com/iiiiiei/dsh-zh-gloss/releases)
> 里的 `dsh-l10n-zh-<版本>.tar.gz` 解包，效果等同。

### 第 2 步 · 装进 web profile

```bash
cp -R dist/dsh-l10n-zh ~/.dsh/profiles/node_modules/
```

然后编辑 `~/.dsh/profiles/web/cordis.patch.yml`，在末尾追加（保留原有条目）：

```yaml
- insert:
    - id: l10n-zh
      name: 'dsh-l10n-zh'
```

### 第 3 步 · 重启并验证

重启 dsh 服务器（DSH Desktop：菜单「服务器 → 重启」；命令行：重启 `dsh web` 进程），
浏览器打开 Web UI 后体检：

```bash
curl -s localhost:3080/api/l10n-zh/status | python3 -m json.tool
```

看到 `"ok": true` 即生效。最后确认设置 → 语言为「中文」。

> [!IMPORTANT]
> 重启后务必核对进程是新启动的：`ps aux | grep dsh/lib/bin.js` 看启动时间。
> 旧进程若未退净会占住 3080 端口，新进程将静默退出，你会误以为装上了旧版。

## 升级已安装版本

```bash
cd l10n-zh && git pull
bash scripts/pack.sh
rm -rf ~/.dsh/profiles/web/node_modules/dsh-l10n-zh
cp -R dist/dsh-l10n-zh ~/.dsh/profiles/node_modules/
# 重启服务器 → 刷新网页
```

## 卸载（随时，完全还原）

```bash
# 1. 删掉 cordis.patch.yml 里的 l10n-zh insert 段（共 3 行）
$EDITOR ~/.dsh/profiles/web/cordis.patch.yml

# 2. 删除插件目录
rm -rf ~/.dsh/profiles/web/node_modules/dsh-l10n-zh

# 3. 重启服务器 —— UI 与从未安装时逐字节一致（有自动化测试保证）
```

原理与可逆性证明见 [03-架构与原理](#03--架构与原理)。

---

## 02-使用指南

## 应用内开关

安装后打开 **设置 → 通用设置 → 语言** 行：语言选择按钮左侧会出现一枚
「汉化：开 / 汉化：关」按钮（视觉借用官方药丸样式，随官方改版自动跟随）。

- **关**：立即停用翻译并逐字节还原官方原样（词典缓存保留，重开更快），无需刷新；
- **开**：立即恢复翻译，同样无需刷新；
- 状态持久化于浏览器 localStorage，重启服务器、重装插件后跟随；
- 真正的 cordis 卸载（见 [01-一键安装](#01--一键安装)）会连开关一起移除。

## 插件注释

**设置 → 插件 → 插件列表**：展开任意插件卡片，会出现一行
「描述：……」——官方列表本身不渲染 package.json 描述，这一行由本插件注入。

- 全量覆盖插件列表可见的 200 个插件（loader 注册表 ∪ Agent 预设组合行 ∪ 运行时挂载行 + 包名别名；`$pkgAliases` 包名→条目 id 映射随词典热更新），
  译文依据各包 `package.json` 官方英文原文校准；
- 已挂载与已停用的插件都会注入（分别锚定「Cordis 状态」行与「配置状态」行）；
- 注入位置与样式跟随官方卡片结构（dl/dt/dd 网格），官方改版自动适配。

## 词典热更新（不重启、不重装）

想补一条翻译、改一处措辞：

```bash
$EDITOR ~/.dsh/profiles/web/node_modules/dsh-l10n-zh/dicts/literals.json
# 保存后刷新网页（Cmd+R）即可
```

三层词条语法（按场景选层）：

| 层 | 文件 | 适用 | 例子 |
|---|---|---|---|
| 键级覆盖 | `dicts/ui.json` | 走官方 t() 但 zh 值缺失/未译 | trajectory 工具栏 |
| 字面量精确 | `dicts/literals.json` 等 | 硬编码英文、后端下发静态串 | System Prompt |
| 模式匹配 | 同上 `patterns[]` | 带路径/数字的动态串 | `Compacted N history items (~X tokens).` |

另外两个专用层：`chromeLiterals`（Read/Write/Edit 这类通用词，只在按钮/标题
等界面骨架内生效，永不误伤聊天内容）；`pluginInfo`（插件注释，键为插件 id）。

**怎么找到该补哪条**：DevTools 选中漏网文案元素，复制**完整**文本（含标点）；
若含变化部分（路径/数字），按模式语法写条目，`$1~$9` 引用捕获组。
删词条 = 该处回退英文原件。

## 覆盖范围速览

| 场景 | 状态 |
|---|---|
| ~~轨迹徽章/计数~~ | 官方 rc.1 已内置（kind.* 键 zh 完整，插件词条自动让位） |
| 轨迹详情面板（状态/已完成/预览/请求耗时/用量字段） | 官方 rc.1 已大部分内置；插件词条自动让位 |
| 斜杠命令释义 ×7 + 执行回执 30+ | ✅ |
| 权限预设名 | 官方 rc.1 已内置（仅可查看/工作区写入/完全访问，译法以官方为准）；预设描述为插件覆盖 |
| 工具卡片标题（读取/写入/编辑/抓取/检查/工具调用） | ✅ 字面量层 |
| 插件列表描述（200 全量） | ✅ |
| 官方已汉化的部分 | 不重复处理，官方优先 |
| 用户聊天内容、代码块、路径、命令输出 | 永不翻译 |
| macOS 原生文件面板（"访达"弹窗本体） | 系统级，网页插件不可达（其宿主报错串已覆盖） |
| 工具名 bash/read/edit、单位 tok/s、TTFT | 有意保留 |

完整清单与边界声明见 [`reports/value-gaps.txt`](https://github.com/iiiiiei/dsh-zh-gloss/blob/main/reports/value-gaps.txt)
与 [`wiki` 各报告](https://github.com/iiiiiei/dsh-zh-gloss/blob/main/reports/)。

## 语言跟随

仅当界面语言为**中文**时生效；English 模式下插件零行为（词典不加载、DOM 不扫描）。
官方后续补齐某处中文译文时，键级覆盖**自动让位**给官方版本（追赶自愈）。

---

## 03-架构与原理

本文解释 dsh-l10n-zh 为什么长这样：一切设计都顺着官方机制顺势而为，不做对抗。

## 1. 官方 i18n 机制速览

dsh 的 Web UI 是一套 **Cordis 客户端插件树**：

- 每个客户端包以 `window.__ModuleLoader__.load({ id, factory })` 形式交付 bundle，
  由宿主侧 `@deepseek-ai/dsh-client-modules` 扫描各包 `package.json` 的 `dsh.client`
  声明，编排出启动图并经 `/plugins/<包名>/client.js?rev=<内容哈希>` 下发。
- 浏览器里的 cordis runner（`dsh-cordis-client-runner`）按依赖序物化每个模块，
  把其导出 `{ name, inject, apply }` 当作客户端插件激活；`inject: ["locale"]`
  声明的服务未就绪时插件会**停靠等待**。
- `@deepseek-ai/dsh-client-locale` 提供 `LocaleRuntime`：
  - 字典注册表 `register(ns, { zh, en })`（命名空间 + 语言已存在时**抛错**——
    官方用这个不变量防止覆盖）；
  - 查找链 `translate`: `ns@当前语言 → ns@en → common@当前 → common@en → 键名`；
  - `publish()` 推进 revision 并唤醒所有 useSyncExternalStore 订阅者。

> 关键推论：因为 `register` 会抛错，第三方插件**不可能也不应该**重注册官方字典；
> 因为查找链经过实例方法 `lookup`，一个运行时包裹点就能惠及全部文案。

## 2. 双层翻译设计

```
React 组件 t("trajectory", "toolbar.duration")
        │
        ▼
LocaleRuntime.lookup(ns,key)   ←── 本插件包裹（第一层）
        │  命中 dicts/ui.json[ns][key] 且语言为 zh ?
        │    官方值已含汉字 → 让位（追赶自愈）
        │    否则 → 返回插件词条；未命中 → 透传官方链
        ▼
官方字典值（zh 缺失时回退 en，再回退键名）
        │
        ▼
渲染进 DOM ──→ MutationObserver ──→ 第二层·字面量映射
             （新增/变更文本节点与 title/aria-label/placeholder）
              literals 精确匹配 → chromeLiterals（界面骨架限定）
              → patterns 正则捕获 → 命中则替换并登记原件
```

| 层 | 数据源 | 适用 | 例子 |
|---|---|---|---|
| 一 | `dicts/ui.json` → `ui[ns][key]` | 走 t() 但 zh 值缺失/未译 | trajectory 工具栏 |
| 二·精确 | `dicts/*.json` → `literals[en]` | 硬编码英文、后端下发静态串 | System Prompt、命令释义 |
| 二·chrome | `chromeLiterals[en]` | 通用单词，仅按钮/标题内生效 | Read→读取 |
| 二·模式 | `patterns[]` | 带路径/参数的动态串 | 目录选择宿主报错 |
| 注入 | `pluginInfo[id]` | 插件列表描述（官方不渲染） | include→组合加载 |

第二层为什么安全：

- **整词精确匹配**（折叠空白后全等），不会误伤子串；
- `CODE/PRE/SVG/TEXTAREA/contentEditable` 一律跳过（含 characterData/
  裸文本节点直达路径的父级补查，代码块动态更新不会误译）；
- 官方用户消息气泡（`[data-chat-flow-kind="user"]`）内的文本与属性**永不改写**；
- 每次改写前把 `{original, written}` 登记进 Map——同一节点重复扫描永远以原件为
  基准，**不会叠加翻译**；官方中途改写的值视为新的原件（自动再基准化）；
- 节点从 DOM 移除时随 mutation 记录同步注销（注销前先还原），登记地图不随
  长会话增长；
- 词条被移除时自动回退英文（原件还在）。

## 3. 设置页注入器（开关与插件注释）

一个挂在 `document.body` 上的 MutationObserver（childList+subtree，50ms 去抖），
在设置弹窗出现时驱动两类增强：

- **语言行开关**：用官方 `lookup("settings.locale", "language.title")` 取当前
  语言的「语言」标题文案做锚（跨语言、跨官方改版稳定，不依赖哈希类名），
  把开关插到语言选择药丸的**顶层祖先**之前（官方 Menu 组件会给按钮包一层
  span 容器，直接插按钮前会因父级不匹配抛 NotFoundError）；
- **插件卡片注释**：以「Cordis 状态」（已挂载）或「配置状态」（停用）行为锚，
  用**独占容器判定**向上找卡片——某层恰好包含 1 个词典已知插件名 = 卡片边界；
  ≥2 个 = 已越界（会串台）立即放弃。描述以 dt/dd 对直接插入官方 dl 网格
  （多包一层容器会因网格布局不渲染）。

React 渐进渲染会造成 querySelector 与 insertBefore 之间的竞态——所有插入操作
都有 try/catch + 200ms 重试收敛。

## 4. 热插拔的可逆性保证

1. **安装/卸载走 cordis 生命周期**：补丁层 insert/remove 后由官方 loader 加载/停用；
2. **卸载 = 逆放**：所有副作用都经 `ctx.effect()` 登记 disposer——lookup 包裹
   装回原函数（引用同一性有测试断言）、观察器 disconnect、全部文本/属性
   逐字节还原（仅回写"仍归我们所有"的值，官方中途改写的值不碰）、
   注入的开关/描述行移除、本地词典缓存清除；
3. **词典热更新不走 rev 缓存**：bundle 是代码（极少变动，受官方内容哈希缓存管理），
   词典是数据——宿主半边 `/api/l10n-zh/dicts` **每次请求现读磁盘**
   （`Cache-Control: no-store`），浏览器半边每次页面加载与语言切换时重新拉取。

## 5. 性能与功耗画像

- 无轮询、无 rAF、无 interval；唯一定时器是 30ms 变更去抖，随突变自动归零；
- 全量 DOM 扫描仅发生在首挂载/词典到达/语言切换三个低频事件；
- 每页加载 + 每次切语言各一次词典 fetch；localStorage 缓存消除首屏英闪；
- 拉取失败按 1.5s/4s 退避重试两次即止；
- 三段式查词：全局 literals O(1) → chromeLiterals（词表命中才付 closest 代价）
  → patterns（ASCII 预筛 + 单遍正则）；
- 移除节点即时注销登记，长会话内存不随聊天记录增长；
- 后台标签页：浏览器节流定时器，扫描自动推迟（保证收敛，前台无影响）。

## 6. 与"修改官方源码"方案对比

| 方案 | 升级安全性 | 可逆性 | 维护成本 |
|---|---|---|---|
| 改官方包内文件 | ❌ npx 更新即丢失 | 手工反悔 | 高（散弹式改动） |
| 重打包/patch 官方前端产物 | ❌ 同上 | 差 | 高 |
| **本插件（运行时包裹 + 数据词典）** | ✅ 官方升级最多需要补词条 | ✅ 删条目即还原 | 低（纯 JSON） |

---

## 04-构建与发版

面向本仓库的开发者与贡献者。

## 目录结构

```
├── plugin/                     # 插件本体（交付物源码）
│   ├── package.json            #   dsh.client 声明：platform=web, 注入官方 locale 模块
│   ├── lib/index.js            #   宿主半边：GET /api/l10n-zh/dicts（现读磁盘）+ /status
│   ├── lib/client.js           #   浏览器半边：双层翻译引擎 + 设置页注入器（手写官方 bundle 格式）
│   └── dicts/                  #   词典（热更新区）：ui / literals / 20-trajectory / 30-plugin-info
├── tests/selftest.mjs          # 离线自测：141 项断言（含微型 DOM 桩，确定性驱动）
├── tests/simulation/           # 浏览器真实模拟推演：假宿主 + 真插件 + 真词典
├── tools/scan-locale-gaps.mjs       # 官方包缺口扫描器（键级+值级）
├── tools/check-literal-liveness.mjs  # 词条存活性核查（键/字面量/插件释义三源对照）
├── scripts/pack.sh             # 打包（语法校验→词典校验→自测→组装）
├── reports/                    # 调研报告存档（值级缺口/访达专项/后端文案）
└── wiki/                       # 本文档
```

## 本地开发循环

```bash
# 1. 改词典（纯数据）→ 部署目录热生效
cp plugin/dicts/*.json ~/.dsh/profiles/web/node_modules/dsh-l10n-zh/dicts/
#    刷新网页即生效，无需重启

# 2. 改代码（lib/*.js）→ 需要重新打包部署
bash scripts/pack.sh
rm -rf ~/.dsh/profiles/web/node_modules/dsh-l10n-zh
cp -R dist/dsh-l10n-zh ~/.dsh/profiles/node_modules/
#    重启服务器（并核对进程启动时间！）→ 刷新网页
```

## 测试矩阵

| 层 | 命令 | 覆盖 |
|---|---|---|
| 离线自测 | `node tests/selftest.mjs` | 141 项：宿主合并容错、双层翻译、各跳过边界（含直达路径）、属性再基准化、官方补译让位、登记/注销、开关启停、插件描述注入（挂载/停用/未收录/防串台）、卸载逐字节还原、退避重试、缓存 |
| 浏览器推演 | `node tests/simulation/server.mjs` 后开 `127.0.0.1:8931` | 47 项真实浏览器场景（S1–S19）：真实 MutationObserver/定时器/localStorage/fetch 下的全链路，含敌意环境（locale 契约破坏→惰性）与首屏缓存相位 |
| 缺口扫描 | `node tools/scan-locale-gaps.mjs` | 官方包键级+值级缺口清单（升级后重跑） |

打包脚本已内置：语法校验 → 全部 `dicts/*.json` 校验（含正则可编译性）→ 离线自测
→ 组装 → 剔除 `.DS_Store`。任何一步失败即中止。

## 调试探针

浏览器控制台执行 `localStorage.setItem("dsh-l10n-zh:debug","1")` 后刷新，
注入器执行轨迹会写入 `window.__l10nDebug`（上限 80 条）。排查设置页开关/
插件注释问题首选。

## 版本与发版

版本号规则：`0.<功能>.<修复>`（功能位在新能力落地时 +1）。发版流程：

1. 更新 `plugin/package.json` 版本号与 `wiki/09-版本历史.md`；
2. `bash scripts/pack.sh` 产出 `dist/dsh-l10n-zh-<版本>.tar.gz`；
3. git tag + GitHub Release 附上 tar.gz；
4. 官方 dsh 升级后：重跑扫描器核对缺口，必要时同步更新
   `plugin/lib/index.js` 里的 `VERIFIED_BASELINE`。

## 词典维护约定

- 文件名序即合并序（`10-` `20-` `30-` 前缀控制层叠，后读覆盖先读）；
- 带动态部分的串一律进 `patterns`（正则锚定首尾，`$1~$9` 引用捕获组），
  避免误伤同前缀的其他文案；
- 通用单词（Read/Write/Edit/Search/Code/Fetch/Inspect）只进 `chromeLiterals`；
- 翻译依据：官方包源码 / `package.json` 原文，不凭空造词；
  产品专名（Cordis、Full access 场景下官方保留的英文术语）保持官方风格。

---

## 05-更新机制

dsh 处于开发者预览期，官方迭代频繁且可能有破坏性变更。本插件的更新策略是：
**最坏结果 = 个别文案回到英文，永远不会是界面损坏**——因为一切触点都是
"未命中即透传官方链"。

## 三道防线

| 防线 | 机制 | 失效表现 |
|---|---|---|
| 装载期 fail-inert | locale/webServer 契约检查，不可用即惰性（不向 cordis 抛错） | 插件不生效，UI 正常 |
| 运行期隔离 | 坏词典按文件隔离、坏正则跳过、锚点找不到静默跳过 | 对应功能缺失，其余正常 |
| 追赶自愈 | 键级命中时回查官方值，官方补出含汉字译文 → 插件让位 | 官方补译零冲突，插件自动收缩 |

## 升级后的标准流程

```bash
# 1. 照常升级并重启 dsh，然后体检：
curl -s localhost:3080/api/l10n-zh/status | python3 -m json.tool
#    关注 officialDshVersion / pluginBaseline / drift 三个字段
```

- `drift: false` 且界面无异常 → 无需任何动作；
- `drift: true` → 官方版本已偏离验证基线，执行第 2 步核对：

```bash
# 2. 重跑缺口扫描（两个参数都可省略）
node tools/scan-locale-gaps.mjs reports/value-gaps.txt
```

- 键级缺口 → 补 `dicts/ui.json`；
- 新的硬编码/后端文案 → 在 DevTools 复制完整原文，补 `literals` 或 `patterns`
  （语法见 [02-使用指南](#02--使用指南)）；
- 新增插件 → 补 `dicts/30-plugin-info.json`（依据其 package.json 描述）。

```bash
# 3. 重新打包覆盖部署
bash scripts/pack.sh
rm -rf ~/.dsh/profiles/web/node_modules/dsh-l10n-zh
cp -R dist/dsh-l10n-zh ~/.dsh/profiles/node_modules/
# 重启服务器（核对进程启动时间）→ 刷新网页

# 4. 顺手把 VERIFIED_BASELINE 更新为新版本号（plugin/lib/index.js），
#    下次 drift 检测重新有了基准。
```

## 历史上踩过的坑（对官方升级同样适用）

| 症状 | 根因 | 处置 |
|---|---|---|
| 重启后行为像旧版 | 旧进程未退净占住 3080，新进程 EADDRINUSE 静默退出 | `pkill -f dsh/lib/bin.js` 后重启，核对 `ps` 启动时间 |
| 设置页开关消失 | 官方改了语言行/弹窗结构，锚点找不到 | fail-inert：开关不出现但翻译不受影响；等本仓库适配 |
| 某词突然不翻了 | 官方改了原文文案 | 用 DevTools 取新原文，补一条词条即可 |
| 界面出现异常 | （理论上不应发生） | 卸载插件验证是否与本插件相关，提 issue |

## 词典是纯数据

整套追赶成本 = 重跑一条命令 + 补几行 JSON。词典不含代码、不参与 bundle 构建，
官方任何升级都不需要改插件本体（除非官方改的是 i18n 机制本身——那会被
装载期契约检查捕获并惰性降级，不会白屏）。

---

## 06-安全与风险

## 代码触面（全部可审计）

本插件**没有**构建步骤、没有压缩、没有第三方依赖——两个 JS 文件即全部运行时代码，
逐行可读：

| 文件 | 行数 | 干什么 |
|---|---|---|
| `plugin/lib/index.js` | ~200 | 宿主侧：读 `dicts/*.json` 并应答两个只读 GET 路由 |
| `plugin/lib/client.js` | ~740 | 浏览器侧：lookup 包裹 + MutationObserver 扫描 + 设置页注入 |

## 攻击面分析

- **网络**：只监听已存在的 dsh webServer（127.0.0.1），新增两条**只读**路由；
  不接受 POST/写操作、不接收外部输入（`?t=Date.now()` 仅用于防缓存）。
- **文件系统**：只读 `dicts/` 目录（自身目录内）；不写任何文件。
- **DOM**：只改写文本节点与 4 个展示属性（title/aria-label/placeholder/
  aria-description）；不注入 script、不 eval 页面内容、不触碰表单值；
  代码区/用户气泡有硬护栏。
- **凭据**：不读取 cookie/token/会话内容；localStorage 只存词典缓存与本插件
  开关状态（无敏感信息）。
- **词典正则**：来自本地 JSON 文件；坏正则在编译期跳过并 console.warn，
  不会 ReDoS 页面（条目均为短锚定模式，无嵌套量词）。

## 供应链与信任

- 零 npm 运行时依赖 → 无依赖链投毒面；
- `tools/scan-locale-gaps.mjs` 使用 `eval` 解析官方包内字典字面量——
  这是**本地开发工具**，仅应针对本机已安装的官方包运行，勿对不可信来源的
  bundle 使用（代码内有注释标明信任边界）；
- 词数据可被任何人审阅（纯 JSON），欢迎对译文提 PR。

## 风险声明

> [!WARNING]
> - 本插件为**非官方社区项目**，与 DeepSeek 官方无关联；官方不对其行为背书。
> - 插件直接操作 Web UI 的 DOM 与 `LocaleRuntime.lookup`。官方 dsh 处于
>   开发者预览期（可能有破坏性变更），升级后请按 [05-更新机制](#05--更新机制)
>   体检。最坏情形为翻译失效（fail-inert 设计保证不会白屏/崩溃）。
> - 若你把 dsh webServer 暴露到非回环地址，本插件的两个只读路由会同样暴露
>   （仅泄露词典内容，无敏感数据），但请自行评估整体暴露面。

## 隐私

无遥测、无上报、无外部请求。词典 fetch 只发往本机 dsh 服务器。

---

## 07-体检命令

只读体检三件套，任何时候怀疑插件状态异常都可按序执行。

## 1. 服务器侧状态

```bash
curl -s localhost:3080/api/l10n-zh/status | python3 -m json.tool
```

```jsonc
{
  "ok": true,                    // 插件已加载且路由就绪
  "plugin": "dsh-l10n-zh",
  "dictsDir": "…/dsh-l10n-zh/dicts",
  "officialDshVersion": "0.1.7-rc.1", // 探测到的官方版本（null=探测不到）
  "pluginBaseline": "0.1.7-rc.1",   // 插件验证基线
  "drift": false,                // true=官方已偏离基线，建议重跑扫描器；null=无法探测
  "files": [                     // 词典文件清单；解析失败的会带 error 字段
    { "file": "10-backend-copy.json", "mtimeMs": … },
    …
  ],
  "literalCount": 116,           // 合并后的词条计数
  "patternCount": 18,
  "pluginInfoCount": 154
}
```

**判读**：`ok:false` 或 404 → 插件未加载（检查 patch.yml 与进程启动时间）；
`files[].error` → 对应词典 JSON 写坏了，其余文件不受影响；`drift:true` →
见 [05-更新机制](#05--更新机制)。

## 2. 词典内容抽查

```bash
curl -s localhost:3080/api/l10n-zh/dicts | python3 -m json.tool | less
```

确认你的新词条已在线（编辑词典后无需重启，此接口每次现读磁盘）。

## 3. 客户端侧（浏览器）

- 设置 → 通用设置 → 语言行左侧有「汉化：开/关」按钮 → 客户端模块已激活；
- 想看注入器内部轨迹：控制台 `localStorage.setItem("dsh-l10n-zh:debug","1")`
  刷新后读 `window.__l10nDebug`。

## 4. 离线自测（仓库内）

```bash
node tests/selftest.mjs     # 141 项全过 = 插件本体逻辑健康
```

## 快速故障对照

| 症状 | 第一步检查 |
|---|---|
| /status 404 | patch.yml 的 insert 段 + 服务器进程启动时间（旧进程占端口是最常见根因） |
| 界面部分英文 | /status 的 drift + `tools/scan-locale-gaps.mjs`；新文案补词条 |
| 开关不见了 | 官方设置页结构变更 → debug 探针看锚点；翻译不受影响 |
| 个别插件无描述 | 该插件 id 未收录（对照 /dicts 的 pluginInfo 段） |
| 怀疑冲突 | 应用内开关关闭对比；或按 [01](#01--一键安装) 完全卸载对照 |

---

## 08-常见问题

**Q：官方不是自带中文吗，为什么还需要这个插件？**
A：官方有完整的 zh/en 体系，但存在四类漏网：键在而 zh 值没翻（轨迹工具栏）、
硬编码英文不走 t()（标签页标题）、后端下发的数据文案（斜杠命令释义/执行回执）、
官方 UI 压根不渲染的信息（插件描述）。本插件只补这些缺口，官方已翻好的绝不重复处理。

**Q：插件会拖慢 Web UI 吗？**
A：不会。无轮询、无定时循环；页面不动它零动作。全量扫描只发生在首挂载/词典到达/
语言切换三个低频事件，平时只随真实 DOM 变更做 30ms 去抖的增量扫描，
每节点成本是一次 O(1) 字典查找。详见 [03-架构与原理 §5](#03--架构与原理)。

**Q：为什么 l10n 这个名字？**
A：l10n = localization（本地化）的行业标准缩写（首字母+中间10个字母+尾字母），
zh 是中文的语言代码（ISO 639-1，与官方字典键一致）。含义是"dsh 的中文本地化补全"。

**Q：官方升级后插件会坏吗？**
A：最坏结果是个别文案回到英文，不会白屏或崩溃——一切触点都是"未命中即透传官方链"，
官方契约变更时插件整体惰性降级。追赶成本 = 重跑扫描器 + 补几行 JSON。
见 [05-更新机制](#05--更新机制)。

**Q：为什么有的英文不翻？（bash / read / TTFT / tok/s / 工作区名）**
A：有意保留。工具名是 agent 实际调用的标识符（翻了会对不上号）；TTFT/tok 是
技术缩写与单位；工作区名和代码内容属于你的数据。想翻工具名说一声即可补。

**Q：「添加工作区」弹出的访达面板为什么还是英文？**
A：那是 macOS 系统原生面板（宿主经 osascript 弹出），面板文案由 macOS 系统语言
决定，任何网页插件都无法触达——这是系统级边界。该流程的错误弹窗英文串已全部覆盖。

**Q：应用内开关和卸载有什么区别？**
A：开关=临时停用（翻译立即还原，词典缓存保留、开关仍在设置页、随时重开）；
卸载=从 cordis 层移除插件本体（连开关一起消失、本地缓存清除、UI 逐字节回官方原状）。

**Q：改了词典要重启吗？**
A：不用。词典每次请求现读磁盘，保存后刷新网页即生效。改 `lib/*.js` 代码才需要
重新打包 + 重启服务器。

**Q：多个浏览器/设备各自要设置开关吗？**
A：是。开关状态存于各浏览器自己的 localStorage，互不同步（词典缓存同理）。

**Q：能翻译日文/其他语言吗？**
A：架构与语言无关（换词典即可），但当前只交付了中文词典。理论上做
`dsh-l10n-ja` 只需替换 `TARGET_LOCALE` 与词典内容。

**Q：会话里的代码块/我打的英文会被改写吗？**
A：不会。CODE/PRE/SVG/TEXTAREA/contentEditable 一律跳过；用户消息气泡
（官方 `data-chat-flow-kind="user"` 标记）有额外硬护栏，整词撞上词条也不改。

---

## 09-版本历史

## v0.4.12（2026-09-23）

用户实测反馈的唯一漏网补译：

- 设置→Agent 预设页红字 **「dsh: profile reload requires the root Include entry」**——出自 dsh-app-boot 的 `${binName}:` 模板 throw，经 `patchReload: live` 的错误通道上屏；已入后端字面量层（→「dsh：重载 profile 需要根 Include 条目」），词典热生效；
- 同族 `${binName}:` 报错共 8 处，多为启动期 stderr / 带 path 参数的模板，不直接上屏——仅收实测上屏者，避免死词条（存活性纪律）。

## v0.4.11（2026-09-23）

0.1.7-alpha.2 → rc.1 全树审计与落地：

- **词典面差异仅 1 条**：plugin-manager 的 statusBeta 官方已译（实验性），无需动作；其余占位类条目与 alpha.2 完全一致；
- **注册表 180 id 零缺口**、cordis 三技能描述逐字未变（3 条字面量全部命中）、存活性零死条（官方键全集 1472→1506，新增键全部官方自带 zh）；
- **修正 v0.4.10 的命名空间错误**：ui-settings-subagent 的词典实际注册于 `settings.subagent`（register(NS,{zh,en}) 的 NS 常量），此前误写 subagent-model-selection-settings 导致 subagentTitle 覆盖从未生效——教训：**多 NS 包要追到 register 调用点的常量取值，不能只看包内的 NS 常量清单**；
- `VERIFIED_BASELINE` → `0.1.7-rc.1`；自测 141 项、浏览器推演 47 项全绿。

## v0.4.10（2026-09-23）

后端 0.1.7-alpha.2 词典增量校准：

- **pluginInfo 182→200 条**：补 18 个新注册表 id——插件管理三面（plugin-manager / ui-plugin-manager / tool-plugin-manager）、账号系（deepseek-account / account-controller / ui-settings-account）、authorization、agent-preset-registry、config-editor、office-to-pdf、workspace-changes、job-controller、cordis-inspect-providers、ui-sidebar-browser、四个新设置分区（agent-loop / shell / subagent / web-search）；译法取官方 README.zh；别名 175→193；
- **7 个新 UI 包实测官方 zh 已完整**（须知所列「全英文待补」与 0.1.7-alpha.2 实际不符），仅占位类 zh==en（Beta / v{version} / URL 示例等，不译类）——无需键级补录；
- **技能菜单改版跟进**：cordis 预设技能迁移到 dsh-agent-preset 包且描述全部改版；2 条旧字面量替换为 3 条新描述（新增 cordis-composition-reference）；
- **让位清理 13 条**：轨迹工具栏 8 键、chat 紧凑开关、skill 行标题、plan chip 官方已正式翻译；删除 transcript.normal、subagentModelSelectionTitle 两个消失键；subagentTitle（官方占位 Subagent）接入新 ns `subagent-model-selection-settings`；
- backend-copy 删 2 条死串（Add provider / Custom provider）；存活性工具新增 SKILL.md 语料源（技能描述类字面量的真源）；
- `VERIFIED_BASELINE` → `0.1.7-alpha.2`；自测 141 项、浏览器推演 47 项（S10 让位语义改用仍是占位的 tab.schema 驱动）全绿；
- **环境注记**：0.1.7 的 settings.yaml→profile 迁移会丢语言偏好与欢迎提示确认（旧值仍在 `settings.yaml.imported`：`locale.preference: zh`、`welcomeNoticeVersion`）——界面回退英文属迁移副作用，设置里切回中文即恢复；另有 9 月 16 日起遗留的 0.1.6 旧后端进程待清。

## v0.4.9（2026-09-15）

用户实测反馈「三处未生效」的根因修复：

- **directory-picker 系三行（auto/host-native/client-native）无描述**：词典缺 native/browse 条目；且运行时挂载行的 `code` 是内容哈希而非条目 id——补 3 词条 + 3 包名别名，键解析经 `$pkgAliases` 命中（`directory-picker-native` / `ui-directory-picker-native` / `ui-directory-picker-browse`，译法取官方 README.zh）；
- **家族插件行无描述**：用户注册表行的「完整名称」是无作用域裸名（如 `dsh-plugin-norm`），被 0.1.6 新路径「含 `/` 才算包名」守卫拒掉——放宽为形状判定（拒空串/含空格/非模块字符）；
- **旧注入路径在 0.1.6 DOM 上越界**：无词条行被误挂邻行词典键、裸 dt/dd 破坏 dl 网格（实测 `ui-directory-picker-native` 行被误挂 `directory-picker` 描述）——检测到「完整名称/Module」锚点即整体让位，旧路径仅服务 ≤0.1.5；
- 家族 5 插件（l10n-zh/plugin-norm/theme-sdk/mini-dialog/desktop-bridge）描述对齐用户 package.json 措辞；
- `/` 技能菜单 cordis 预设 2 条英文描述（cordis-plugin-development、editing-cordis-compositions）进字面量层；
- 自测 141 项（+6：哈希行别名/误挂回归/裸包名行）、浏览器推演 46 项（+3：S18a/b、S19a）全绿；线上验收 data-slot-error=0、五家族行+三 picker 行+技能菜单全部中文。

## v0.4.8（2026-09-15）

官方升级 0.1.6-alpha.1 的词典校准 + 插件列表改版适配：

- 词典让位：轨迹徽章/详情字段/Turn·Step·Request 标签、enter 行为（conversation ns）、
  @会话引用、/命令目录、权限预设 UI、图片查看——官方 0.1.6 已全部内置，插件词条删除；
- 词典补录：`tab.schema`/`skill.row.title`/`plan.chip.label`/子智能体卡片标题 4 个占位键；
- 插件释义重整：loader 注册表 18 个 id 改名迁移、21 个下线清理、44 个新写
  （Web 终端/归档会话/排程/PTC 等），并补录 Agent 预设组合行（persona/present/持久终端等）
  ——共 180 条；词典内嵌 `$pkgAliases` 包名→条目 id 映射；
- 代码适配：0.1.6 插件列表改版（ui-settings-plugin-inventory 详情行）注入路径重写
  （包名别名 + 预设条目 id 双路键解析，同包多 id 行不串台；克隆格子保持 dl 网格；
  旧 DOM 路径保留兜底）；修复卸载时描述 dd 残留的存量 bug；
- 基线 `VERIFIED_BASELINE` → `0.1.6-alpha.1`；自测 135 项、浏览器推演 43 项全绿。

## v0.4.7（2026-09-03）

- **rc.1 client 面适配**（修复全页白屏事故）：
  - 白屏根因：rc.1 起官方 `LocaleRuntime.lookup(ns, key, chain)` 新增第三参
    （fallback 链外提），固定 `(ns, key)` 签名的 monkey-patch 转发时丢 chain，
    官方 lookup 内部遍历 undefined 抛 TypeError，sidebar/conversation 渲染槽
    炸成 error 槽。修复 = 包裹签名改透传 `(...rest)`，对官方签名演进免疫；
  - 注入器自身调用 `lookup("settings.locale", …)` 同样缺 chain —— 改走
    `translate()`（内部自解析链），并补键名回退守卫；
  - 卸载还原兼容原型方法形态（优先删除实例自有属性）；
  - 验收：重启后浏览器实测 `data-slot-error` 数量为 0，开关/注释恢复；
  - `VERIFIED_BASELINE` → `0.1.6-alpha.1`。
## v0.4.6（2026-08-29）

- 审计修复：`officialDshVersion` 先 realpath 解链再探测（pnpm 符号链接安装形态下
  版本漂移检测失效的问题）；扫描器 eval 补信任边界注释；
- 工程化：新增 `.gitignore` / `LICENSE`，清理 `.DS_Store` 残留；
- 文档：wiki 按 DSH-MacOS 结构重写为 9 章，README 对齐其惯例；开源发布。
## v0.4.5（2026-08-29）

- 插件注释全量实装：插件列表 180 个可见条目全部收录（loader 注册表 + Agent 预设组合行 + 别名映射），
  译文依据各包 package.json 官方英文原文校准；
- 修复描述串台：独占容器判定（某层恰 1 个已知名=卡片边界，≥2 个=越界拒绝）；
- 已停用插件注入支持（配置状态行双锚点）。

## v0.4.3 – v0.4.4（2026-08-29）

- 修复插件注释不渲染：官方卡片为 dl 网格布局，描述改为直接插入 dt/dd 对；
- 按真实 DOM（li>cardDetails>dl>div>dt+dd）重写注入器。

## v0.4.0 – v0.4.2（2026-08-29）

- 新增插件列表描述注入功能（pluginInfo 词典层 + 宿主路由透传 + 客户端注入器）；
- 徽章术语对齐 ZCode 惯例（用户消息/助手消息/系统提示词/工具调用）；
- 新增 Provider→模型供应商、Tool calls→工具调用次数、Duration/Timing source/
  Session timestamps/Hierarchy 等轨迹详情词条；
- 技能描述改菜单短译（修复溢出）。

## v0.3.0 – v0.3.3（2026-08-29）

- 新增应用内开关（设置→通用设置→语言行左侧，热启停 + localStorage 持久化）；
- 修复真实环境注入失败：官方 Menu 组件 span 包裹层适配 + insertBefore 竞态重试；
- 全量英文扫描补录：轨迹徽章（ASSISTANT/USER/TOOL/COMPACTED）、Turn/Step/Request
  计数模式、详情面板全字段、耗时页签、/model 描述、Session log 按钮、权限预设名。

## v0.2.0（2026-08-29）

审计 13 项修复全落地：

- 内存：登记最小化 + removedNodes 即时注销（长会话不增长）；
- 安全：直达路径补 SKIP_TAGS/contentEditable 父级检查；用户气泡硬护栏
  （`data-chat-flow-kind="user"`）；
- 修复 publish 自递归（原实现靠 try/catch 吞栈溢出）；
- 韧性：词典 localStorage 首屏缓存（消除英闪）、拉取失败退避重试、
  `/status` 版本漂移回声、宿主 register 护栏；
- 自愈：官方补译让位（CJK 探测）；
- 性能：三段式查词（literals O(1) → chrome 惰性 closest → patterns 预筛单遍）；
- 修复扫描器空参崩溃、pack.sh 词典校验盲区、产物混入 .DS_Store；
- 自测 39 → 84 项；新增浏览器真实模拟推演（tests/simulation/，38 项）。

## v0.1.0（2026-08-25）

首个可用版本：

- 双层翻译架构（键级覆盖 + 字面量/模式映射 + chrome 作用域）；
- 宿主词典路由（现读磁盘、按文件序合并、坏文件隔离）；
- 卸载逐字节还原；词典热更新；离线自测 35 项；
- 官方包缺口扫描器、三份调研报告、初版 wiki。
