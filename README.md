<div align="center">

# 自留地 · Firefly-blog

> llx2333 的个人博客源码，在 [Firefly](https://github.com/CuteLeaf/Firefly) 主题基础上深度二次开发
>
> ![Node.js >= 22](https://img.shields.io/badge/node.js-%3E%3D22-brightgreen)
> ![pnpm >= 11](https://img.shields.io/badge/pnpm-%3E%3D11-blue)
> ![Astro](https://img.shields.io/badge/Astro-7-orange)
> ![GitHub License](https://img.shields.io/github/license/llx2333/Firefly-blog)

🏠 **主站**：[blog.adoai.me](https://blog.adoai.me)（Cloudflare Pages）
🪞 **镜像**：[blog-gh-img.adoai.me](https://blog-gh-img.adoai.me)（GitHub Pages）

</div>

---

这个仓库不是主题模板，而是我的博客本身。底子来自 [CuteLeaf](https://github.com/CuteLeaf) 开发的 [Firefly](https://github.com/CuteLeaf/Firefly) 主题（一个基于 Astro 7 + Svelte + Tailwind CSS 的清新博客主题，最初 fork 自 [fuwari](https://github.com/saicaca/fuwari)），我在它上面加了一整套**浏览器内写作系统**、**本地音乐库**，重做了日历热力图、代码块缩进参考线等细节，并搭了双部署管线。技术随笔、踩坑记录和废话都种在[自留地](https://blog.adoai.me)里。

## ✨ 我的改造

### 📝 网页编辑器（核心功能）

博客内嵌了一整套写作中心（`src/pages/write.astro` + `src/components/write/`），**生产环境可用**：用 GitHub token 登录（浏览器直接调 GitHub `/user` 接口验证身份），打开任意一篇文章点「编辑」就能原地修改，发布时通过 Contents API 直接提交回 master。从此写博客不再需要「打开项目 → 本地编辑 → 命令行 push」这一整套流程。

![网页编辑器](./public/assets/images/posts/2026-11-13-guan-yu-zhe-ge-bo-ke-wang-zhan/网页编辑器.png)

- **CodeMirror 6 内核**：编辑 / 分栏 / 预览三种布局，可选 Vim 模式（`@replit/codemirror-vim`）
- **Lua 配置系统**：草稿分支 `lua/` 目录存放配置，`init.lua` 为入口，浏览器内用 wasmoon 跑真 Lua VM。`ff.opt` 调选项（缩进宽度、自动换行、Vim 开关、缩进参考线、布局），`ff.map` 自定义键位，支持多文件 `require`——把 Neovim 的配置习惯搬进了浏览器
- **暂存草稿**：没写完的内容提交到专门的 `write-drafts` 分支，跨设备不丢；提交信息带 `[CI Skip]` 不触发构建。进入编辑器时自动探测草稿，只有草稿与线上版本不同且更新时才弹横幅，可载入 / 丢弃 / 忽略；发布后草稿自动清理
- **插图随文保存**：Ctrl+V 粘贴或插入图片先存浏览器内存，暂存 / 发布时才真正上传，支持随文改名与孤儿图清扫
- **预览滚动同步**：VSCode 式行号锚点（`data-line` 双向插值），编辑区和预览区逐块对齐
- **缩进参考线**：容器级连续竖线，贯通开 / 闭括号行，对齐 VSCode 分段语义

### 🎵 本地音乐库

播放器本体继承自主题，我把歌单换成了 **39 首本地曲目**（`src/config/musicConfig.ts`，local 模式），加装专辑封面，删掉了主题示例曲。导航栏有常驻入口，支持列表循环 / 单曲 / 随机、音量与进度拖动。

### 📅 日历与热力图

侧边栏日历做了瘦身（去掉每日数字格与星期头），年度发文热力图重做配色：暗色模式空档提亮、空格透明 + 细描边拉开格距、热力图跟随选中月高亮，另加年份导航。点任意日期可查看当日文章。

### 🧱 文章页代码块缩进参考线

自研 `rehype-indent-guides.mjs` 插件，把编辑器里的缩进参考线语义带到文章页代码块，亮暗色模式均适配。

### 🚀 双部署

- **主站**走 Cloudflare Pages：GitHub 集成监听仓库，push 后自动拉代码、构建、推全球 CDN
- **镜像**走 GitHub Pages：`.github/workflows/deploy.yml` 只监听 master 的 push，自动构建发布
- 草稿分支的提交带 `[CI Skip]`，两边都不会为暂存草稿白跑构建

### 🔧 构建管线

`pnpm build` 串联了一串自定义脚本（`scripts/`）：清空 Astro 内容层缓存 → 生成 GitHub 卡片数据 → LQIP 占位图 → VNDB 封面下载 → Astro 构建 → 看板娘资源裁剪 → 字体子集化 → 内联脚本 esbuild 压缩 → Pagefind 搜索索引。另有 Biome CI（`.github/workflows/biome.yml`）把关代码质量。

### 其他细节

主题存储键版本化（`ff2.` 前缀，避免旧缓存污染）、Fancybox v6 灯箱交互修复、Expressive Code 原生复制按钮恢复、dev watcher 拦截盘根扫描防止进程被杀等，详见提交历史。

## 🍀 继承自 Firefly 的功能

以下能力来自上游主题，按需配置使用（大部分页面开关在 `src/config/siteConfig.ts`）：

- Astro 静态生成 + Swup 页面过渡、响应式布局、亮暗色 / 跟随系统、360° 主题色、四种壁纸模式
- Pagefind 全文搜索、i18n 多语言 UI、沉浸式阅读、文章置顶 / 系列 / 分类 / 标签
- Markdown 扩展：提醒块、GitHub 仓库卡片、wiki-link、图片网格、Mermaid / PlantUML 图表、Expressive Code 代码块
- 动态（类微博）、项目展示、书签导航、相册、留言板、打赏页，以及追番 / Bangumi / VNDB / MyAnimeList 等收藏页（本站多数已关闭）

完整配置说明见 [Firefly 官方文档](https://docs-firefly.cuteleaf.cn/)。

## 🚀 快速开始

> 环境要求：Node.js ≥ 22、pnpm ≥ 11

```bash
git clone https://github.com/llx2333/Firefly-blog.git
cd Firefly-blog
pnpm install
pnpm dev          # http://localhost:4321
```

站点配置集中在 `src/config/`（标题、主题色、导航、页面开关等），文章在 `src/content/posts/`。

**注意**：网页编辑器与本仓库绑定——`src/utils/write/github.ts` 里的 `WRITE_REPO`（owner / repo）是硬编码的。如果你克隆本仓库自用，需要改成自己的仓库，并准备一个有 Contents 读写权限的 GitHub token；草稿分支 `write-drafts` 与 `lua/` 配置目录也会在你的仓库里自动建立。

## 🧞 常用命令

| 命令 | 作用 |
| :-- | :-- |
| `pnpm dev` | 启动本地开发服务器（`localhost:4321`） |
| `pnpm build` | 完整构建管线，输出至 `./dist/` |
| `pnpm preview` | 本地预览构建产物 |
| `pnpm check` | Astro 诊断 |
| `pnpm type-check` | TypeScript 类型检查 |
| `pnpm lint` / `pnpm format` | Biome 检查 / 格式化 |
| `pnpm new-post <filename>` | 创建新文章 |
| `pnpm new-d <content>` | 创建一条动态 |
| `pnpm lqips` / `pnpm github-cards` | 单独生成 LQIP / GitHub 卡片数据 |

## 🙏 致谢

- [CuteLeaf](https://github.com/CuteLeaf) 的 [Firefly](https://github.com/CuteLeaf/Firefly)——本博客的主题底子，二次开发受益匪浅
- [saicaca](https://github.com/saicaca) 的 [fuwari](https://github.com/saicaca/fuwari)——Firefly 的最初源头

## 📝 许可协议

本项目遵循 [MIT license](https://mit-license.org/) 开源协议，详见 [LICENSE](./LICENSE)。

- Copyright (c) 2024 [saicaca](https://github.com/saicaca) - [fuwari](https://github.com/saicaca/fuwari)
- Copyright (c) 2025 [CuteLeaf](https://github.com/CuteLeaf) - [Firefly](https://github.com/CuteLeaf/Firefly)
- Copyright (c) 2026 [llx2333](https://github.com/llx2333) - Firefly-blog（二次开发部分）

根据 MIT 协议可自由使用、修改、分发，但需保留上述版权声明。喜欢的话欢迎给[本仓库](https://github.com/llx2333/Firefly-blog)点个 star。