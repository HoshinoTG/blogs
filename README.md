# HoshinoTG 的博客

基于 [Hugo](https://gohugo.io/) + [Stack](https://github.com/CaiJimmy/hugo-theme-stack) 主题的静态博客，部署在 Cloudflare Workers（Static Assets）。

## 技术栈

| 组件 | 版本 / 说明 |
| --- | --- |
| Hugo | 0.170.1（extended） |
| Stack | v4.0.3，以 git submodule 方式安装 |
| Dart Sass | 1.108.2（Hugo ≥ 0.170 已移除 libsass，必须单独安装） |
| 主题皮肤 | Blue Archive（`assets/scss/custom.scss` + 首页头图） |
| 部署 | Cloudflare Workers + Static Assets（Workers Builds，推送 `main` 自动构建） |

## 目录结构

```text
.
├── archetypes/default.md       # 新建文章模板
├── assets/
│   ├── img/avatar.jpg          # 站点头像
│   ├── img/favicon.png         # 站点图标
│   ├── img/ba/hero.jpg         # 首页头图（官方壁纸）
│   └── scss/custom.scss        # Blue Archive 皮肤样式
├── layouts/
│   ├── home.html               # 首页布局（头图 + 文章列表）
│   └── _partials/ba-hero.html  # 头图 partial
├── content/
│   ├── _index.md               # 首页
│   ├── post/                   # 文章（page bundle，一篇一个目录）
│   └── page/                   # 独立页面：关于、归档、搜索
├── hugo.toml                   # 站点与主题配置
├── themes/hugo-theme-stack/    # Stack 主题（submodule）
└── .gitmodules
```

## 本地开发

### 1. 准备环境

需要 **Hugo extended ≥ 0.157**（本机为 0.170.1）和 **Dart Sass**。

Arch / CachyOS 系可以直接安装：

```bash
sudo pacman -S dart-sass
```

其他系统见 [Hugo 的 Dart Sass 安装说明](https://gohugo.io/functions/css/sass/#dart-sass)。

如果本机没有全局的 `sass`，也可以使用随项目下载的版本（`tools` 目录未提交，只存在于当前开发机）：

```bash
export PATH="$PWD/.tools/dart-sass:$PATH"
```

### 2. 拉取主题并预览

```bash
git clone git@github.com:HoshinoTG/blogs.git
cd blogs
git submodule update --init --recursive
hugo server -D
```

浏览器打开 <http://localhost:1313/>。`-D` 表示同时渲染草稿。

### 3. 新建文章

```bash
hugo new content post/my-new-post/index.md
```

把 frontmatter 里的 `draft` 改成 `false` 即可发布。封面图直接放进文章目录，并在 frontmatter 里写 `image: cover.jpg`。

## 站点配置

常用配置都在 `hugo.toml` 的 `params` 段：

- `params.sidebar`：头像、副标题、emoji
- `params.widgets`：首页 / 文章页右侧的小组件
- `params.article`：目录、阅读时间、版权声明
- `params.comments`：评论系统（默认关闭，可换成 giscus、waline 等）
- `menu.social`：侧边栏社交图标

修改站点标题、地址：`hugo.toml` 顶部的 `title` 和 `baseURL`。

## 更新主题

```bash
cd themes/hugo-theme-stack
git fetch --tags
git checkout v4.x.x        # 换成目标版本
cd ../..
git add themes/hugo-theme-stack
git commit -m "chore: bump Stack theme"
```

## 主题定制（Blue Archive）

在 Stack 基础上做了一套蔚蓝档案风格的皮肤：

| 内容 | 位置 |
| --- | --- |
| 配色 / 卡片 / 标签 / 头图样式 | `assets/scss/custom.scss` |
| 首页头图布局 | `layouts/home.html` + `layouts/_partials/ba-hero.html` |
| 头图图片 | `assets/img/ba/hero.jpg`（建议 1600×900） |
| 头像 | `assets/img/avatar.jpg` |
| 站点图标 | `assets/img/favicon.png` |

想换头图，直接替换 `assets/img/ba/hero.jpg` 后重新构建即可；想改文案，
编辑 `layouts/_partials/ba-hero.html`。

素材来源：《蔚蓝档案》国服官网（<https://bluearchive-cn.com/>）的官方壁纸，
头像为官方 Hoshino 插画。素材版权归 NEXON Games / Yostar 所有，仅用于个人
博客的装饰，站点页脚也保留了版权说明。

> 注意：`layouts/home.html` 覆盖了主题的同名文件，升级 Stack 后如果首页结构
> 有变化，需要对照主题的 `layouts/home.html` 同步一下。

## 部署到 Cloudflare

当前项目跑在 **Cloudflare Workers（Workers Builds + Static Assets）** 上，
构建产物由 Wrangler 上传，仓库里的 `wrangler.toml` 已经配好：

- `name = "blogs"`：Worker 名称
- `assets.directory = "./public"`：上传 Hugo 的输出目录
- `not_found_handling = "404-page"`：找不到页面时返回 Hugo 生成的 404 页面

Workers Builds 里按下面填：

| 配置项 | 值 |
| --- | --- |
| Build command | 见下方命令 |
| Deploy command | `npx wrangler deploy`（默认值，不用改） |
| 环境变量 | `HUGO_VERSION` = `0.170.1`（Production 和 Preview 都要加） |
| 生产分支 | `main` |

构建命令（复制成一行）：

```bash
curl -fsSL https://github.com/sass/dart-sass/releases/download/1.108.2/dart-sass-1.108.2-linux-x64.tar.gz | tar -xz -C /tmp && export PATH="/tmp/dart-sass:$PATH" && hugo --gc --minify --cleanDestinationDir
```

说明：

- Cloudflare 只会安装 Hugo 本体（extended），不会带新版 Dart Sass；
  镜像里自带的 1.62.1 与 Hugo 0.170 的嵌入式协议不兼容，所以命令里先下载
  Dart Sass 1.108.2 并加入 `PATH`。
- 站点正式地址写在 `hugo.toml` 的 `baseURL`（当前是
  `https://blogs.hoshinot.top/`），换域名时改这里即可。
- 主题是 submodule，Cloudflare 克隆仓库时会一起拉取；如果构建日志提示
  找不到主题，把命令开头加上 `git submodule update --init --recursive &&`
  即可。
- 如果以后想搬回 Cloudflare Pages：构建命令相同，输出目录填 `public` 即可。

## License

文章内容版权归作者所有；主题部分遵循其原有 GPL-3.0 许可。
