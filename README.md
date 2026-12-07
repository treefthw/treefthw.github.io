# 个人主页 · Personal Portfolio

一个零依赖的单文件个人介绍页，纯手写 HTML / CSS / 原生 JS，可直接托管到 GitHub Pages。

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `index.html` | 整个网站都在里面，样式与脚本已内联，无外部依赖、无构建步骤 |
| `README.md` | 本说明文件 |

## 本地预览

双击 `index.html` 用浏览器打开即可；或在目录下执行：

```bash
python -m http.server 8000
```

然后访问 <http://localhost:8000>。

## 部署到 GitHub Pages

### 方式一：仓库根目录（推荐，个人主页）

1. 新建一个公开仓库，仓库名必须是 `<你的用户名>.github.io`。
2. 把 `index.html` 推到默认分支（`main`）根目录。
3. 打开仓库 `Settings → Pages`，`Source` 选 `Deploy from a branch`，分支选 `main`、目录选 `/ (root)`，保存。
4. 等 1–2 分钟，访问 `https://<你的用户名>.github.io`。

### 方式二：普通仓库的项目页

1. 新建任意名字的仓库，把 `index.html` 推到 `main` 分支。
2. `Settings → Pages` 中同样选择 `main` / `/ (root)`。
3. 访问 `https://<你的用户名>.github.io/<仓库名>/`。

命令速记：

```bash
git init
git add index.html README.md
git commit -m "init: personal portfolio"
git branch -M main
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git push -u origin main
```

## 上线前替换这些内容

用编辑器全局搜索替换即可：

| 位置 | 现状 | 改成 |
| --- | --- | --- |
| 姓名 | `林一`、`LY`、导航 Logo `L` | 你的名字 / 姓名首字母 |
| 社交链接 | `https://github.com/yourname` | 你的 GitHub 地址 |
| 邮箱 | `hello@example.com` | 你的邮箱（建议用 GitHub 的 noreply 邮箱防爬） |
| X 账号 | `https://x.com/` | 你的主页，没有可删掉该链接 |
| 简介、项目、经历 | 示例文案 | 你的真实内容 |
| 技能百分比 | `data-w="95"` 等 | 按实际调整，0–100 |
| 头像 | 首字母色块 | 把 `<span class="initials">LY</span>` 换成 `<img src="avatar.jpg" alt="林一">`，图片放同目录 |
| 页面标题与描述 | `<title>`、`meta description` | 有利于搜索和分享卡片展示 |

> 注意：`<meta property="og:*">` 是社交平台分享预览用的，替换标题和描述后分享链接才会有正确的预览文案。

## 页面包含

- 吸顶毛玻璃导航 + 滚动高亮当前区块
- 首屏打字机效果、渐变标题、浮动头像卡片
- 数字滚动统计、技能进度条（滚动到可视区才动画）
- 项目卡片（跟随光标的光晕、悬停上浮）
- 时间轴式经历、联系区块
- 明暗主题切换（跟随系统偏好，选择记忆在 localStorage）
- 移动端汉堡菜单、响应式布局
- 顶部阅读进度条、回到顶部
- 尊重 `prefers-reduced-motion`，系统开启「减少动态效果」时关闭所有动画

## 自定义配色

改 `:root` 里的变量即可，一处生效全局：

```css
:root{
  --accent:#7c6cff;    /* 主强调色 */
  --accent-2:#22d3ee;  /* 渐变第二色 */
  --accent-3:#ff6b9d;  /* 渐变第三色 */
  --bg:#08090d;        /* 深色背景 */
}
```

`html[data-theme="light"]` 下面是浅色模式的一套变量，两套都要改才协调。

## 说明

页面里的姓名、公司、项目、数据均为示例内容，用于展示排版与交互，请替换为你自己的真实信息后再发布。
