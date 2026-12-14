# 小猫日记本 · Cat Diary

一个安静的个人日记与相册应用。**纯前端单文件**：没有后端、没有构建步骤、没有任何 npm 依赖，所有数据保存在你自己的浏览器 `localStorage` 里。

界面为杂志式 editorial 风格：米白纸感底色、黑色衬线大标题、细线分隔、大量留白，无渐变、无卡通插画。

> 打开即用，关掉也还在。数据不上传、不联网、不会被同步到任何服务器。

## 功能简介

- **首页**：最近照片作为主视觉、总篇数 / 本月 / 连续记录三段统计（含近 7 天柱状条）、最近日记列表、极简月历（有记录的日子带一个点、今天描边、可翻月、点日期直接筛选）。
- **写日记**：标题、日期、天气、心情（7 种，以细色点 + 文字呈现）、标签、正文；正文实时字数统计。
- **我的日记**：关键词搜索（标题 / 正文 / 标签）、按心情筛选、按日期筛选、三种排序。
- **详情 / 编辑 / 删除**：完整阅读单篇日记，随时修改；删除前二次确认。
- **相册**：多选或拖拽上传，自动压缩（长边 1200px、JPEG 0.78）后存本机；杂志式照片墙；点开灯箱可写一句话、上一张 / 下一张、删除；实时显示本地占用。
- **密码保护**：首次打开引导设置密码（至少 4 位，可填提示语、也可跳过）；之后打开需输入；顶栏可一键重新锁定；设置里可修改或关闭。
- **设置**：数据概览、导出 JSON（含相册）、导入 JSON（合并且不覆盖）、正文字号、清空全部数据。
- **本地存储**：`localStorage`，键名 `cat-diary:entries:v1`（日记）、`cat-diary:album:v1`（相册）、`cat-diary:lock:v1`（密码哈希）。
- **响应式**：桌面为顶部细线导航，手机上切到底部标签栏。

## 本地运行方式

**方式一：直接双击**

双击 `index.html`，用浏览器打开即可（`file://` 协议下功能完全可用）。

**方式二：起一个本地静态服务器**（可选，更接近线上环境）

```bash
cd cat-diary
python3 -m http.server 8080
```

然后访问 <http://localhost:8080>。

## 部署方式（GitHub + Vercel）

### 1. 推送到 GitHub

```bash
git init
git branch -M main
git add .
git commit -m "初始化小猫日记本 Web 应用"
gh repo create cat-diary --public --source=. --remote=origin --push
```

### 2. 部署到 Vercel

```bash
vercel --prod
```

首次部署时的选择：

| 提问 | 选择 |
| --- | --- |
| Set up and deploy? | `Y` |
| Which scope? | 你的账号 |
| Link to existing project? | `N` |
| What's your project's name? | `cat-diary` |
| In which directory is your code located? | 直接回车（当前目录） |
| Framework preset | `Other`（无框架 / 纯静态） |
| Build Command | 留空 |
| Output Directory | `.` |

也可以在 vercel.com 里 Add New → Project → 导入该仓库，效果相同，且之后 `git push` 会自动部署。

### 3. 后续更新

```bash
git add .
git commit -m "更新内容"
git push
```

推送到 GitHub 后 Vercel 会自动重新部署；也可以手动执行 `vercel --prod`。

## 项目结构

```
cat-diary/
├── index.html    # 全部内容：HTML + CSS + JS，单文件
├── README.md
└── .gitignore
```

## 数据说明与限制

- 日记与照片只存在于当前浏览器 / 当前域名下，换浏览器、换设备、清除站点数据都不会保留。
- localStorage 通常上限约 5MB；相册压缩后大约能放 25~40 张，页面里有占用提示，接近上限时先删照片或导出备份。
- 迁移请用「设置 → 导出备份」导出 JSON（含相册 base64），在新环境「设置 → 导入备份」恢复。
- **密码只起遮挡作用，不是加密**：它挡得住随手打开页面的人，但懂开发者工具的人可以直接读取浏览器里的数据，不要用它保存真正敏感的内容。
- 忘记密码无法找回，只能在开发者工具里删除 `cat-diary:lock:v1` 后重设，日记与照片不受影响。

## 技术说明

单个 `index.html`，内联全部 CSS 与 JavaScript（原生语法，零依赖）。密码用内置的纯 JS SHA-256 计算哈希后存储，不保存明文，也不依赖 `crypto.subtle`，因此在 `file://` 下同样可用。

## 回归测试

`../.authbits/test-app.js` 用 jsdom 跑真实交互，覆盖结构、密码设置 / 锁定 / 解锁 / 关闭、新增、搜索、筛选、编辑、删除、照片上传、灯箱、说明保存等 67 项断言：

```bash
cd ../.authbits && node test-app.js
```

## 许可

个人使用随意，开心就好。
