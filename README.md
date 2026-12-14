# 小猫日记本（Cat Diary）

一个温柔、安静的猫咪主题日记本。**纯前端单文件应用**：没有后端、没有构建步骤、没有任何 npm 依赖，所有数据保存在你自己的浏览器 `localStorage` 里。

> 打开即用，关掉也还在。数据不上传、不联网、不会被同步到任何服务器。

## 功能简介

- **首页**：粉白奶油风主视觉（云朵上的小猫插画）、今日日记 / 开心时刻 / 连续记录三张统计卡（含近 7 天迷你柱状图）、悬浮「查看日记」卡片、今日心情环、心情分布条、日记日历热力（按心情着色，可翻月、点日期直接跳转）、最近日记。
- **写日记**：标题、日期、天气、心情（7 种猫咪表情）、标签、正文；正文实时字数统计。
- **我的日记**：关键词搜索（标题 / 正文 / 标签）、按心情筛选、按日期筛选、三种排序。
- **详情 / 编辑 / 删除**：完整阅读单篇日记，随时修改；删除前二次确认。
- **设置**：数据概览、导出 JSON 备份、导入 JSON 备份、阅读字号切换、清空全部数据。
- **本地存储**：数据写入浏览器 `localStorage`（键名 `cat-diary:entries:v1`），刷新、关标签页、重启浏览器都不会丢。
- **响应式**：桌面为顶栏 + 卡片网格，手机上自动切到底部标签栏。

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

这是纯静态站点，**不需要**配置 Build Command，**不需要**安装任何依赖，也**不需要**后端 API。

### 3. 后续更新

```bash
git add .
git commit -m "更新内容"
git push
```

推送到 GitHub 后 Vercel 会自动重新部署；也可以在本地手动执行：

```bash
vercel --prod
```

## 项目结构

```
cat-diary/
├── index.html    # 全部内容：HTML + CSS + JS，单文件
├── README.md
└── .gitignore
```

## 数据说明

- 日记只存在于当前浏览器 / 当前域名下，换浏览器、换设备、清除浏览器数据都不会保留。
- 想迁移或备份，请在「设置 → 导出备份」导出 JSON 文件，在新环境「设置 → 导入备份」恢复。
- 清空浏览器站点数据会一并清空日记，建议定期导出。

## 许可

个人使用随意，开心就好。
