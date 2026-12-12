# 校园清单 · Campus Checklist

面向在校学生的轻量待办管理 Web 应用：把班群通知、聊天记录和截图自动整理成带分类、优先级、截止日期的结构化待办，并提供到期提醒、月度时间轴和对话问答型智能体。

纯静态单页应用（`index.html` + 本地云 SDK），无需构建、无需后端服务器，可直接用浏览器打开，也可以直接部署到 GitHub Pages。

---

## 在线地址

| 用途 | 地址 |
| --- | --- |
| **联调 / 演示（AI 问答可用，WorkBuddy 域名同源）** | https://campus-guest-checklist-13198.app.workbuddy.host/?sharecode=H3FQ2A32GR |
| 小组应用（集成版待发布，当前仍是旧版） | https://campus-guest-checklist-93196.app.workbuddy.host/?sharecode=LURAEYGTMA |
| 完整功能版（旧个人版，AI 识别 / 账号同步可用） | https://campus-guest-checklist.app.workbuddy.host/?sharecode=R5ZNJVAVPN |
| 本仓库部署后的 GitHub Pages（代码 / 静态展示） | https://15000237536.github.io/campus-checklist/ |

> 三个地址的清单数据不互通：未登录时清单保存在各自域名的浏览器 `localStorage` 里；登录后的云端数据跟随页面里 `window.__CLOUD_CONFIG__` 所绑定的那个应用。
> 当前根目录 `index.html` 是**同源可用版（13198）**：已激活云服务并开启 LLM，代码与云配置同源，AI 问答在 13198 域名下可用。原 **93196 绑定版**已归档到 `93196绑定版/index.html`，供成员 2 原地更新原链接时使用。
> 注意：GitHub Pages 域名与云配置不同源，Pages 版只能看界面和代码，**AI 问答 / 登录 / 云同步会 403**（详见下方功能限制表）；正式运行请用 WorkBuddy 域名。

---

## 目录结构

```
.
├── index.html                      # 站点主文件（全部 HTML / CSS / JS 都在这里）
├── vendor/
│   └── workbuddy-cloud-sdk.js      # 云端 SDK（相对路径引用，子路径部署可用）
├── 成员1-交付/                     # 小组集成版交付物（成员 1 → 成员 3）
│   ├── 成员1-新增代码.js            # 新增逻辑的纯 JS 源文件（权威版）
│   ├── 成员1-新增代码片段.html      # 带 <script> 包裹、可整段复制的片段
│   ├── 线上原始版本-备份.html       # 改动前的线上原版（292,110 字节）
│   └── 集成前备份.html             # 成员 2/3 完成、成员 1 集成前的版本
├── 同源可用版-13198/               # 13198 联调站点源码（与根目录 index.html 一致）
│   ├── index.html
│   └── vendor/workbuddy-cloud-sdk.js
├── 93196绑定版/                    # 93196 小组应用绑定版（供成员 2 原地更新原链接）
│   └── index.html
├── 恢复问答-操作说明.md              # 原地更新 93196 的步骤与验收清单
├── 给成员三-交接包.md               # 界面层联调交接文档
├── 提示词-闲聊与具体任务判别.md      # AI 提示词设计文档
├── .nojekyll                       # 让 GitHub Pages 保留原样文件，不走 Jekyll
├── .gitignore
└── README.md
```

---

## 本地预览

直接双击 `index.html` 即可，或者起一个静态服务器（推荐，更接近线上环境）：

```bash
cd campus-checklist-github
python3 -m http.server 8000
# 浏览器打开 http://localhost:8000
```

---

## 上线到 GitHub Pages

### 方式 A：网页上传（最简单，不用装任何工具）

1. 登录 GitHub → 右上角 **+** → **New repository**，仓库名随意（例如 `campus-checklist`），选 **Public**，**不要**勾选初始化 README（本地已有）。
2. 在新建的空仓库页点 **uploading an existing file**（或 `Add file` → `Upload files`），把本目录下的 `index.html`、`vendor/`、`提示词-闲聊与具体任务判别.md`、`.gitignore`、`.nojekyll`、`README.md` 一起拖进去，提交。
   - 也可以直接解压 `campus-checklist-github-pages.zip`，把里面所有文件拖进去。
   - **注意**：`index.html` 必须在仓库**根目录**，不要多套一层文件夹。
3. 仓库 **Settings** → 左侧 **Pages** → **Build and deployment** → Source 选 **Deploy from a branch** → Branch 选 `main` / `/ (root)` → **Save**。
4. 等约 1–2 分钟，页面顶部会显示 `https://<用户名>.github.io/<仓库名>/`，点开即为线上站点。

### 方式 B：命令行推送

```bash
cd campus-checklist-github

# 首次使用先配置身份（已在本仓库做过一次本地提交，可用 --reset-author 改成自己）
git config user.name  "你的GitHub用户名"
git config user.email "你的GitHub邮箱"
git commit --amend --reset-author --no-edit

# 用 gh CLI（需先 gh auth login）
gh repo create campus-checklist --public --source=. --push

# 或者手动加远程后推送
git remote add origin https://github.com/<用户名>/<仓库名>.git
git branch -M main
git push -u origin main
```

推送完成后，同样按方式 A 的第 3 步在 Settings → Pages 里开启部署。

---

## 功能清单

- **待办主流程**：手动录入（分类 / 优先级 / 截止时间）、勾选完成、到期提醒、月度时间轴、深浅色主题、命令面板、快速录入。
- **智能录入**：聊天记录导入（规则引擎判别闲聊）、聊天截图识别（多模态模型 OCR → 关键词 / 待办 / 闲聊结构化 JSON）、「完成并加入待办」一步入库。
- **对话问答型智能体**（1 号成员 · AI 逻辑）：现场读取当前最新清单回答「这周有什么要交的」等问题，系统提示限制只能依据清单、不编造、只读不改。
- **账号与同步**：邮箱注册 / 密码登录 / 验证码登录 / 密码重置、登录后云端拉取清单；另有「游客体验 · 一键进入」本地模式。
- **提示词设计**：区分闲聊与具体任务的 System / User 双层提示词，见 `提示词-闲聊与具体任务判别.md`。

### 智能体接口（小组集成版 · 给界面层调用）

```js
// 界面层（成员 3）调用：
window.aiChatResponder(question, sink)   // → Promise<string>，返回完整回答
//   question  本轮问题（string）
//   sink      成员 3 的 botBubble() 返回的对象：
//             sink.append(delta) 逐字追加 / sink.replace(text) 整段替换 / sink.finish() 收尾

// 逻辑层（成员 1）暴露，供控制台自查：
window.__campusAgent.buildContext()      // → string，当前清单快照（每次现场重读、已脱敏）
window.__campusAgent.askAgent(q, sink)   // → Promise<string>
window.__campusAgent.limits / .model     // 截断与模型参数

// 底层流式通道（截图识别模块暴露，逻辑层复用同一登录态）：
window.__streamText(params, onDelta)     // → Promise<string>
```

`buildContext()` 输出行格式：`- 高数作业 · 截止 2026-12-10 23:59 · 学习 · 未逾期/未注明`

只读约束：只调用 `tasks()` / `state.completed` / `state.deleted` / `formatTime()`，不调用任何持久化或写入接口。

---

## ⚠️ 重要：GitHub Pages 域名下的功能限制

页面里的云端配置（`window.__CLOUD_CONFIG__`）当前绑定的是 WorkBuddy 托管应用 `campus-guest-checklist-93196`（小组集成版），云端网关会按 `publishableKey` **校验请求来源域名**。因此部署到 `*.github.io` 之后：

| 功能 | GitHub Pages | 说明 |
| --- | --- | --- |
| 页面、主题、手动录入、清单本地存储、时间轴、提醒 | ✅ 正常 | 纯前端逻辑 |
| 游客一键进入 | ✅ 正常 | 完全本地，不请求云端 |
| 聊天记录导入（规则引擎） | ✅ 正常 | 本地判别 |
| 截图识别 / AI 问答 | ❌ 大概率 403 | 模型请求发往绑定的托管域名，跨域被网关拒绝 |
| 邮箱注册 / 登录 / 云端同步 | ❌ 大概率 403 | 同上，鉴权接口校验 Origin |

所以 **GitHub Pages 版适合作为代码托管、静态展示和课程交付**；要演示完整的 AI 识别与账号功能，请使用上方表格里的完整功能版链接。这不是代码缺陷，是云端服务的来源域名白名单限制，改前端配置无法绕过（需要为该应用单独开通并绑定新域名）。

---

## 技术说明

- 单文件架构：HTML / CSS / JS 全部内联在 `index.html`，云端 SDK 自托管在 `vendor/`，避免 CDN 不可用导致登录门卡死。
- 清单数据：`localStorage`（key `campus-organizer-v1`），正式账号另有一份云端同步副本。
- 智能体只读：只调用 `tasks()` 与 `state.completed`，不写任何 `state` 字段、不调用持久化接口。
- 提示词硬约束：原文没写日期一律为 `null`，「宁可判闲聊，也不凭空造待办」，抑制模型幻觉。

---

## 小组集成版 · 成员 1 ↔ 成员 3 对接清单

### 分工边界（谁改哪块）

| 部分 | 负责人 | 文件 / 位置 |
| --- | --- | --- |
| 悬浮入口、对话面板、消息气泡、逐字显示 | 成员 3 | `index.html` 内 `#aiChatFab` / `#aiChatDialog` 及「对话问答智能体 · 界面层」脚本块 |
| `buildContext()`、系统提示、脱敏、接通云端流式通道 | 成员 1 | 末尾「成员 1：清单上下文 + 只读 AI 问答」脚本块、本目录 `成员1-交付/` |
| 面板隐私提示、只读声明、约束文案 | 成员 2 | `index.html` 的 `#aiChatDialog` header 等 |
| 三方合并、集成排查 | 成员 1 | `index.html`（已合并完成） |

### 已经对接好的接口（成员 3 不用改界面代码）

- 界面层在提交问题时调用 `window.aiChatResponder(q, sink)`；成员 1 的代码在**页面最后一个脚本块**把它挂上。
- `sink.append(delta)` → 逐字写进助手气泡；`sink.replace(text)` → 整段替换；`sink.finish()` 由界面层在 `finally` 里调用。
- 逻辑层返回完整回答字符串；若返回空串，界面层会显示「清单里没有可用的回答内容」；抛错时显示「抱歉，暂时无法生成回答」。
- 界面层原有的兜底文案「回答服务尚未接入」只在 `aiChatResponder` 未挂载时出现，**集成版不会走到**。

### 成员 1 与成员 3 需要一起确认的 5 件事

1. **挂载时机**：成员 1 的脚本块必须排在界面层脚本块**之后**、`</body>` 之前（当前顺序正确）。不能把它挪进界面层的 IIFE 里。
2. **`sink` 契约**：确认 `botBubble()` 返回对象始终有 `append` / `replace` / `finish`；`append` 收到的是纯文本增量（不是 JSON、不带 markdown 包装）。
3. **只读**：在面板里问一句后刷新页面，核对清单条数、完成状态、`localStorage` 均未变化；逻辑层不得出现 `persist` / `saveState` / `removeTask` 等写操作。
4. **功能验证地址**：联调请直接用 **https://campus-guest-checklist-13198.app.workbuddy.host/?sharecode=H3FQ2A32GR**（已激活云服务 + 开启 LLM，代码与云配置同源，匿名访客可调用；源码见 `同源可用版-13198/`）。`campus-guest-checklist-93196` 小组应用**仍是改动前的旧版**（292,110 字节，无 `buildContext`、无 `aiChatResponder`），若要保住原链接，由持有该应用身份的成员 2 按 `恢复问答-操作说明.md` 原地更新，再由成员 2 完成 ⑥ 发布与测试记录。
   - **实测（2026-12-12）**：93196 的 LLM 接口 `/.cloud/llm/chat/completions` 同源 POST 返回 `200` + SSE；带其他 `Origin` 一律 `403 access_denied: the request origin is not allowed for this client`。所以 GitHub Pages 和任何其他 `*.app.workbuddy.host` 子域都**不能复用 93196 的 `__CLOUD_CONFIG__`**，登录回跳同样只认已登记域名。
   - 这台机器没有 93196 应用的发布身份（部署历史 / `.genie` / `applications.yaml` 里只有另外 3 个应用），因此**无法从这里原地覆盖**，重新发布只会得到新域名。
   - 完整操作步骤见 **[`恢复问答-操作说明.md`](./恢复问答-操作说明.md)**：含按 shareLink 反查原发布目录的命令、原地重发布步骤、验收清单与报错对照。
5. **边界用例**：`__campusAgent.buildContext()` 控制台输出是否只含未完成项、按截止时间升序、无截止排最后、已脱敏；再实问「这周有什么要交的」「哪些已经逾期」，确认回答不编造、按北京时间周一至周日计算。

### 成员 1 交给成员 3 的东西

- 本仓库链接（`15000237536/campus-checklist`），重点三个文件：`index.html`（已合并）、`成员1-交付/成员1-新增代码.js`、`成员1-交付/成员1-新增代码片段.html`。
- 一句话接口说明：`window.aiChatResponder(question, sink)`，界面层只管 `sink.append(delta)`，回答逻辑已接好。
- 本 README 的「对接清单」章节 + 上面的 5 条确认项，作为联调 checklist。
- 两份备份（`线上原始版本-备份.html`、`集成前备份.html`）用于回滚，不需要成员 3 改动。
