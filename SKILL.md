---
name: yeye-plugin-dev
description: Orca 侧边栏插件（yeye-dev-tools / yeye-agent-router）开发、避雷、Worker/Panel 通信清洗、自建 hx-api 鉴权、无感 UI 规范与热重载实测验收手册。适用于开发、调试、重构或发布夜夜系列 Orca 本地插件。
---

# 夜夜插件开发 skills（Orca 插件避雷与验收规范）

本 Skill 沉淀自 `yeye-dev-tools`（Skill 源码工厂）与 `yeye-agent-router`（多 Agent 协作面板）的真实踩坑记录，所有条款均为**硬性规范**，改插件前必读、交付前必验。

---

## 一、Orca WebView 沙盒与 UI 避雷

1. **禁止裸用 `target="_blank"` 或 `window.open()`**
   - Orca 插件面板运行在受限 WebView 沙盒中，外部链接点击会静默失效。
   - **正确做法**：在 `worker.ts` 注册 `shell.openUrl`，校验 URL 白名单（如 `^https://github\.com/...`）后用 `spawn('cmd', ['/c', 'start', '', url], { detached: true, stdio: 'ignore', windowsHide: true }).unref()` 调起系统默认浏览器；`panel.js` 拦截点击并调用 `orcaApi.plugin.request('shell.openUrl', { url })`。
2. **禁止使用原生 `alert()` / `confirm()` / `prompt()`**
   - 统一改用按钮双击二次确认（`dataset.confirm = '1'` + `再点确认` + 2.6s 自动复位）或页面内纯 DOM 模态框。
3. **顶部 Tab 指示条必须脱离文档流**
   - `.top-tabs` 使用 `display: grid; grid-template-columns: 1fr 1fr;` 时，`<div class="tab-indicator">` 必须加 `position: absolute !important; pointer-events: none !important;`，否则会占掉第 1 列把两个 Tab 按钮挤错行。
4. **滚动条统一为 4px 无感透明滑轨**
   - 禁止裸露 Windows 默认白色粗滚动条与上下箭头，统一追加：
     ```css
     *, html, body { scrollbar-width: thin; scrollbar-color: rgba(255,255,255,.14) transparent; }
     *::-webkit-scrollbar { width: 4px; height: 4px; }
     *::-webkit-scrollbar-track { background: transparent; }
     *::-webkit-scrollbar-thumb { background: rgba(255,255,255,.14); border-radius: 999px; }
     *::-webkit-scrollbar-button { display: none; width: 0; height: 0; }
     ```
5. **状态与按钮零冗余原则**
   - 配置类面板改为**修改即 300ms 防抖自动保存**，不要同时堆叠「已保存」角标和「保存配置」按钮；
   - 批量操作与单条操作按状态显隐（已同步为最新时不显示多余发布/更新按钮；无待更新项时提示绿色 `均已最新，无需更新 ✓`，禁止误报红色「失败」）；
   - 更新触发 `location.reload()` 前写 `localStorage` 过渡标记，重载后绿色高亮展示 `更新完成，已为最新 ✓` 停留 3.5 秒再恢复，避免闪回初始态。

---

## 二、Worker ↔ Panel 通信与网络避雷

1. **Handler 返回值必须纯 JSON 清洗**
   - Orca 通信层遇到 `undefined`、`Map`、`Set`、`BigInt` 会直接抛错：`answered with a non-JSON value`。
   - **正确做法**：所有 `orca.panels.handle(...)` 返回前统一 `JSON.parse(JSON.stringify(result))`（或 `toPlainJson(result)`）。
2. **外部网络检测必须加总超时兜底**
   - 批量请求 GitHub API（`api.github.com`）在国内可能较慢或超时，直接串行/长并发会拖垮整个插件 RPC 超时。
   - **正确做法**：单条 `try/catch` 静默降级 + 整批用 `Promise.race([task, new Promise(r => setTimeout(r, 4000))])` 限制总耗时 ≤ 4 秒。
3. **批量操作不要在前端循环调用带双击确认的单条函数**
   - 批量发布/更新应由 CLI（如 `release-skill.cjs --only-new` / `--only-update`）**单次打包、只跑一次 `publish.cjs`**，并在 `worker.ts` 参数白名单中同步放行对应 flag。

---

## 三、自建 `hx-api` 鉴权与 PG17 传参避雷

1. **公开 RPC 严禁把 `sb_publishable_...` 放进 `Authorization: Bearer`**
   - 自建 `hx-api` 会把 `Authorization: Bearer ...` 当成 JWT 验签，`sb_publishable_...` 不是 JWT，放进去必报 **`HTTP 401 Unauthorized`**。
   - **正确做法**：公开只读 RPC（如 `hx_skills_list`）只传 `headers: { 'Content-Type': 'application/json', apikey: REMOTE_API_KEY }`。
2. **PG 原生数组参数必须转成 `{...}` 字面量**
   - 向 `bigint[]` / `text[]` / `uuid[]` 参数传 JS 数组会被序列化成 `"[17]"`，触发 `malformed array literal`。
   - **正确做法**：统一用 `pgArr(arr)` 转为 `"{17}"` 或 `'{"a","b"}'`。

---

## 四、多处同步、热重载与交付前实测验收（强制）

1. **源码多处同步**：修改插件后必须同步覆盖至：
   - 主仓库 `plugins/<slug>/src/`
   - 本机 Orca 插件目录 `C:\Users\25466\.orca\local-plugins\<slug>\src\`
   - 若存在活跃工作树（如 `技能与插件-2\plugins\<slug>\src\`）一并同步。
2. **语法检查**：
   - `node --check plugins/<slug>/src/panel.js`
   - `node --experimental-strip-types --check plugins/<slug>/src/worker.ts`
3. **强制热重载（含前端 WebView 刷新）**：
   - 仅跑 `orca plugin install` + `restart` 只会重启后台 `worker`，**不会销毁/刷新已打开的前端 WebView**（`open` 只会聚焦旧 WebView）。
   - 修改 `panel.html` / `panel.js` / `panel.css` 后，必须走完整销毁重建链路：
     1. `orca plugin install "$env:USERPROFILE\.orca\local-plugins\<slug>" --json`（确认 `"ok": true` 与新 `contentHash`）
     2. `orca plugin disable local.<slug>`（销毁旧 WebView）
     3. `orca plugin enable local.<slug> --approve <fingerprint>`（重新启用）
     4. `orca plugin open local.<slug>`（全新加载新版面板）
4. **同步发布社区防倒灌（强制）**：
   - 改完本机插件后，**必须**同步至主仓库 `plugins/<slug>/` 并执行 `node "技能与插件\release-skill.cjs" <slug>` 发布更新到线上社区站，确保云端社区版本号 ≥ 本机，彻底杜绝后续点「检查更新 / 从社区拉取更新」时被旧包倒灌回退。
5. **交付前实测验收**：
   - 凡涉及网络请求或 CLI 调度，交付前必须用 Node/CLI 真跑一次确认返回 `HTTP 200` / 退出码 `0`，**禁止未经实测直接报“已修好”**。


---

## 五、双插件职责边界与核心逻辑经验

两款插件分工明确，**严禁职责串台**：

### 1. `yeye-dev-tools`（Skill 源码工厂 · 作者生产台）
- **定位**：纯粹管理**自制原创 Skill** 的本地源码 ↔ 线上社区双向流转，不混入他人安装的外部 Skill。
- **四态状态机与按钮规则**：
  - `待发布`（本地有、线上无）→ 显示 **`发布`**；
  - `待更新线上`（线上已有、本地有改动）→ 显示 **`更新线上`**；
  - `线上有新版`（其他设备发了新版）→ 显示 **`拉取到本地`**（若本地同时有未发布改动先确认防误覆）；
  - `已发布`（本地与线上一致）→ **不显示多余发布/更新按钮**。
- **删除按钮文案与边界**：统一叫 **`下架删源码`**（删除仓库 `skills/<slug>`、本地 ZIP、`factory-registry.json` 并从社区下架），与多目录卸载插件清晰区分。
- **「校验线上」双向差异核对（`factory.diff`）**：
  - 实时比对线上 `hx_skills_list` 与本地 `skills/` + `factory-registry.json`，展示三类差异并由用户决策：
    - `localOnly`（线上已删、本地残留）→ 可选 **`补发到线上`** 或 **`清理本地残留`**（只清本地不动线上）；
    - `remoteOnly`（线上有、本地缺失）→ 可选 **`拉取到本地`**（自动补登 `factory-registry.json`）；
    - `versionDiff`（版本不一致）→ 可选 **`更新线上`** 或 **`拉取覆盖本地`**；
  - 无差异时绿色高亮提示 **`本地与线上完全一致（N/N），无差异 ✓`**。
- **批量操作**：`一键发布`（`--only-new`）与 `一键更新线上`（`--only-update`）拆分为两颗独立按钮，单次打包、只跑一次 `publish.cjs`；无对应条目时直接绿色提示 `均已最新，无需更新 ✓`。

### 2. `yeye-agent-router`（多 Agent 协作面板 + Skill 管家 · 使用者控制台）
- **任务派活页**：
  - 顶部保留单颗铺满的蓝色 **`多Agent协作指令`** 主按钮；下方 **`快捷指令`**（`＋ 挂载 Skill` / `＋ 存常用词`）每张卡片右侧自带独立 **`复制`** 按钮（点一下复制单条提示词）并保留开关供多 Agent 组合；
  - 卡片左侧中文标题支持**双击原地行内编辑**（后面绿色 `$skill-id` 本体不变），悬停解释浮层延时 **1500ms** 且在点击/双击编辑标题时严格抑制弹窗；
  - 右上角刷新图标（`#scanBtn`）并发执行 `env.detect` + `loadLocalSkillPreviews()`（同时刷新本机 Agent、模型与本地 `SKILL.md` 摘要），`syncHeaderButtons()` 动态同步其悬停 `title` 含本地 Skill 计数；
  - 彻底去掉「保存配置」按钮、「已保存」角标与「恢复默认」按钮，任何配置修改 **300ms 防抖自动静默保存**（自动保存期间忽略 `routing.changed` 回推，避免打断输入框焦点）。
  - 全插件只保留顶部**唯一一颗「检查更新」语义动态按钮**（**禁止**在底部弹出多余的 `#updateBar` 横幅，所有更新提示统一收口于此）：
    1. 常态 `检查更新` → 点击变 **蓝紫脉冲 `检查中…`**（`.state-checking`）；
    2. 无新版闪显绿色 `已是最新 ✓` 复位；有新版变 **琥珀金 `从社区拉取更新` / `从社区拉取 (N)`**（`.state-update`，明确拉取方向防误点覆盖本地未发布代码）；
    3. 二次点击变 **天蓝脉冲 `更新中…`**（`.state-updating`，依次更新社区/GitHub Skill 及插件自身）；
    4. 完成变 **翡翠绿 `更新完成 ✓`**（`.state-ok`，触发重载时用 `localStorage.yeye_just_updated` 保活提示 3.5 秒）→ 自动恢复 `检查更新`。
- **Skill 管家页**：
  - **全机 7 端统筹**：自动探测 Agents 通用、Codex、Claude、WorkBuddy、OpenCode、Gemini、Antigravity 7 个技能目录，支持一键全端补齐与全机彻底卸载（`removeSkillAll` 递归删 7 端，绝不碰仓库源码）。
  - **GitHub + 社区双源管理**：
    - 顶部提供 **「粘贴 GitHub 链接一键导入」**（支持仓库或 `/tree/<branch>/<subpath>`，下载 zipball 定位 `SKILL.md`、写入 `.source.json` 记下仓库与 SHA 并全端安装）；
    - 筛选栏内置 **`GitHub`** 标签卡，卡片提供可点击仓库链接（走 `shell.openUrl` 调系统浏览器）；
    - **防无穷更新铁律**：仅当 `status === 'update_available'`（本地版本/SHA 确实落后于线上）时才显示单条「更新到本地」与批量更新入口，更新完自动隐藏。

---

## 六、统一 UI 设计语言与无感交互规范

1. **视觉风格**：深色毛玻璃卡片（`glass-surface` / `lg-glass`）、低饱和度半透明边框、4px 透明无感上下滑轨道。
2. **列表排序**：Skill 列表统一按 `slug` 字母顺序（A→Z）升序排列，便于快速定位。
3. **语义色规范**：
   - 绿色（`state-ok` / `tag-ok`）：已发布、已全端同步、本地与线上一致；
   - 蓝色（`btn-primary`）：主操作（复制派活指令、补齐、一键发布/更新）；
   - 橙色（`tag-dirty`）：待发布、待更新线上、长期未用提示；
   - 红色（`state-danger` / `tag-err`）：异常、二次确认危险操作（`再点确认` / `再点确认卸载`）。
4. **窄侧边栏防爆版**：所有头部操作栏与 Tab 栏使用 `flex-wrap` 或等宽 `grid-template-columns: 1fr 1fr`，按钮文字强制 `white-space: nowrap`，避免窄屏折行错位。
