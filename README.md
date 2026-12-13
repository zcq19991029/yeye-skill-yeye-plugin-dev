# 夜夜插件开发规范与避雷手册（`yeye-plugin-dev`）

> **一句话定位**：专为开发、调试、重构和发布夜夜系列 Orca 侧边栏插件（`yeye-dev-tools` / `yeye-agent-router`）沉淀的**硬性避雷手册与热重载验收规范**——改插件前必读、交付前必验，一次避开所有 WebView 沙盒、通信清洗、自建接口鉴权与热重载深坑。

---

## 一、适用场景与解决的痛点

开发 Orca 本地侧边栏插件时，如果不了解它的 WebView 沙盒和前后端通信机制，几乎必然踩中以下大坑：
- **点外部链接没反应、弹窗直接失效**：在 Orca WebView 里裸写 `target="_blank"`、`window.open()` 或 `alert()` / `confirm()` 会静默失效。
- **改了前端页面却看不到效果**：只跑 `orca plugin install` + `restart` 只重启了后台 `worker`，前端旧 WebView 根本没销毁，白白排查半天。
- **后端一返回就报 `non-JSON value` 或 `401`**：Worker 返回对象里夹了 `undefined`、`BigInt` 直接炸通信层；把 `sb_publishable_...` 塞进 `Authorization: Bearer` 调自建 `hx-api` 必报 `HTTP 401`。
- **本机改好了却被社区旧包倒灌覆盖**：忘了同步主仓库并发布到社区，下次一点「检查更新」直接把新代码覆盖回旧版本。

本 Skill 就是把这些血泪教训写成可执行铁律，典型使用场景包括：

1. **给 `yeye-agent-router`（夜夜 Agent 工作台）加新功能或修 UI**
   - 场景：新增快捷指令卡片、调整「检查更新」状态机或优化「Skill 管家」的 GitHub 导入流程。
   - 效果：自动遵守无感 4px 滚动条、300ms 防抖自动保存、窄侧边栏防爆版与唯一更新入口规范，不把 UI 改乱。
2. **给 `yeye-dev-tools`（Skill 源码工厂）迭代发布逻辑**
   - 场景：调整四态状态机（待发布 / 待更新线上 / 线上有新版 / 已发布）或「校验线上」双向差异核对。
   - 效果：确保批量操作走单次打包 CLI、返回值纯 JSON 清洗、外部网络检测带 4 秒超时兜底。
3. **插件改完后的标准热重载与防倒灌发布**
   - 场景：本地改完 `panel.js` 和 `worker.ts`，准备在 Orca 里实测并同步到线上。
   - 效果：严格执行「多处源码同步 → 语法检查 → `install` / `disable` / `enable` / `open` 销毁重建 WebView → 发布社区防倒灌 → 真跑 CLI/接口验证」完整闭环。

---

## 二、核心能力与执行流程

本 Skill 将插件开发与交付规范拆为 **6 大核心模块**，AI 在改插件时必须逐条落实：

### 1. Orca WebView 沙盒与 UI 避雷
- **外部链接**：禁止裸用 `target="_blank"` / `window.open()`，必须走 `worker.ts` 注册的 `shell.openUrl`（带 URL 白名单校验）调起系统默认浏览器。
- **危险操作确认**：禁止原生 `alert()` / `confirm()` / `prompt()`，统一用按钮双击二次确认（`再点确认` + 2.6 秒自动复位）或纯 DOM 模态框。
- **布局与无感滚动条**：顶部 Tab 指示条必须 `position: absolute !important; pointer-events: none !important;`；全局统一 4px 无感透明滚动条；窄侧边栏按钮强制 `white-space: nowrap`。
- **零冗余交互**：配置项统一 **300ms 防抖自动保存**（不堆「保存配置」按钮和「已保存」角标）；更新重载前写 `localStorage` 过渡标记，重载后绿色高亮展示 `更新完成，已为最新 ✓` 停留 3.5 秒。

### 2. Worker ↔ Panel 通信与网络避雷
- **纯 JSON 清洗**：所有 `orca.panels.handle(...)` 返回前必须经过 `JSON.parse(JSON.stringify(result))`（或 `toPlainJson`），杜绝 `undefined` / `Map` / `Set` / `BigInt` 导致通信崩溃。
- **网络超时兜底**：批量请求 GitHub API 等外部网络时，单条 `try/catch` 降级 + 整批 `Promise.race` 限制总耗时 ≤ 4 秒。
- **批量操作走 CLI**：批量发布/更新由 CLI（`--only-new` / `--only-update`）单次打包执行，不在前端循环调单条双击确认函数。

### 3. 自建 `hx-api` 鉴权与 PG17 传参避雷
- **公开 RPC 鉴权**：公开只读 RPC（如 `hx_skills_list`）只传 `apikey` 头，**严禁**把 `sb_publishable_...` 放进 `Authorization: Bearer`。
- **PG 数组字面量**：向 `bigint[]` / `text[]` / `uuid[]` 传参时，必须通过 `pgArr(arr)` 转为 `"{17}"` / `'{"a","b"}'` 格式，防止 `malformed array literal`。

### 4. 双插件职责边界（严禁串台）
- **`yeye-dev-tools`（Skill 源码工厂 · 作者生产台）**：只管自制原创 Skill 的本地源码 ↔ 线上社区双向流转，包含四态状态机、「下架删源码」与「校验线上」双向差异核对。
- **`yeye-agent-router`（多 Agent 协作面板 + Skill 管家 · 使用者控制台）**：管任务派活、快捷指令、全机 7 端 Skill 统筹与 GitHub/社区双源一键导入更新。

### 5. 多处同步、热重载与防倒灌发布流程（强制）
1. **多处同步**：同步覆盖至主仓库 `plugins/<slug>/src/`、本机 `~/.orca/local-plugins/<slug>/src/` 以及活跃工作树（如有）。
2. **语法检查**：`node --check panel.js` + `node --experimental-strip-types --check worker.ts`。
3. **销毁重建 WebView 热重载**：依次执行 `orca plugin install` → `orca plugin disable` → `orca plugin enable --approve <fingerprint>` → `orca plugin open`。
4. **同步发布社区防倒灌**：执行 `release-skill.cjs <slug>` 推送新版到社区站，确保云端版本号 ≥ 本机。
5. **交付前实测**：凡涉及网络请求或 CLI 调度，必须真跑一次确认 `HTTP 200` / 退出码 `0`。

---

## 三、触发口令与真实对话示例

你可以直接复制下面模板，让 AI 在动插件代码前先加载本规范：

### 示例 1：给「夜夜 Agent 工作台」新增功能
```text
请先读取 $yeye-plugin-dev，严格按规范修改 `yeye-agent-router` 插件：
需求：在「Skill 管家」的筛选栏新增一个按「最近更新」排序的切换按钮。
要求：改完后同步到本机 `.orca/local-plugins`，走完语法检查、disable/enable/open 热重载实测，并同步发布社区防倒灌。
```

### 示例 2：排查 Orca 插件通信报错或 UI 异常
```text
调用 $yeye-plugin-dev 帮我排查 `yeye-dev-tools` 点击「校验线上」时偶发卡死的问题。
重点检查 Worker 返回值是否做了纯 JSON 清洗、GitHub 检测是否加了 4 秒超时兜底、以及自建 `hx-api` 请求头是否正确。
```

---

## 四、目录结构说明

```text
yeye-plugin-dev/
├── SKILL.md        # Orca 插件开发避雷、通信清洗、热重载与双插件职责规范全文
└── README.md       # 本使用说明文档
```

---

## 五、安装与更新方式

> **唯一最新标准（SSOT）**：本 GitHub 仓库是 `yeye-plugin-dev` 技能的**唯一权威源码源（Single Source of Truth）**，所有插件避雷条款与 UI 规范均以本仓库 `main` 分支为最新标准。

### 推荐方式：通过 Orca 插件一键安装与更新（小白首选）
1. 打开 Orca 侧边栏插件 **「夜夜 Agent 工作台 → Skill 管家」**。
2. 点击顶部 **「粘贴 GitHub 链接一键导入」**，粘贴本仓库地址，插件会自动完成下载并同步到本机全部 Agent 目录。
3. 后续规范有新增踩坑记录时，在「Skill 管家」中点击 **「检查更新」→「更新到本地」** 即可一键同步。

### 手动方式（高级用户）
```bash
git clone <本仓库GitHub地址> yeye-plugin-dev
```
将目录复制到你所用 Agent 的 skills 目录（如 `~/.agents/skills/yeye-plugin-dev` 或 `~/.gemini/config/skills/yeye-plugin-dev`）即可。
