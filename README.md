# 校园清单 · Campus Checklist

面向在校学生的轻量待办管理 Web 应用：把班群通知、聊天记录和截图自动整理成带分类、优先级、截止日期的结构化待办，并提供到期提醒、月度时间轴和对话问答型智能体。

纯静态单页应用（`index.html` + 本地云 SDK），无需构建、无需后端服务器，可直接用浏览器打开，也可以直接部署到 GitHub Pages。

---

## 在线地址

| 用途 | 地址 |
| --- | --- |
| 完整功能版（AI 识别 / 账号同步可用） | https://campus-guest-checklist.app.workbuddy.host/?sharecode=R5ZNJVAVPN |
| 本仓库部署后的 GitHub Pages | `https://<你的GitHub用户名>.github.io/<仓库名>/` |

> 两个地址的数据不互通：清单保存在各自域名的浏览器 `localStorage` 里。

---

## 目录结构

```
.
├── index.html                      # 站点主文件（全部 HTML / CSS / JS 都在这里）
├── vendor/
│   └── workbuddy-cloud-sdk.js      # 云端 SDK（相对路径引用，子路径部署可用）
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

### 智能体接口（给界面层调用）

```js
window.__campusAgent.buildContext()                    // → string，当前清单快照，每次调用现场重读
window.__campusAgent.askAgent(q, history, onDelta)     // → Promise<string>
//   q        本轮问题
//   history  历史消息 [{role:"user"|"assistant", content:"..."}]，可省略
//   onDelta  可选，(片段, 累计全文) => void，用于逐字显示
```

输出行格式：`- 高数作业 · 截止 2026-12-10 23:59 · 学习`

---

## ⚠️ 重要：GitHub Pages 域名下的功能限制

页面里的云端配置（`window.__CLOUD_CONFIG__`）绑定的是 WorkBuddy 托管应用 `campus-guest-checklist`，云端网关会按 `publishableKey` **校验请求来源域名**。因此部署到 `*.github.io` 之后：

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
