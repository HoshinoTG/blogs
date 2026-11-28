# HoshinoTG 的博客

基于 [Hugo](https://gohugo.io/) + [Stack](https://github.com/CaiJimmy/hugo-theme-stack) 主题的静态博客，部署在 Cloudflare Pages。

## 技术栈

| 组件 | 版本 / 说明 |
| --- | --- |
| Hugo | 0.170.1（extended） |
| Stack | v4.0.3，以 git submodule 方式安装 |
| Dart Sass | 1.108.2（Hugo ≥ 0.170 已移除 libsass，必须单独安装） |
| 部署 | Cloudflare Pages（推送到 `main` 自动构建） |

## 目录结构

```text
.
├── archetypes/default.md       # 新建文章模板
├── assets/img/avatar.png       # 站点头像（替换同名文件即可）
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

## 部署到 Cloudflare Pages

在 Cloudflare 控制台 **Workers & Pages → Create → Pages → Connect to Git**，选择
`HoshinoTG/blogs` 仓库，然后按下表填写：

| 配置项 | 值 |
| --- | --- |
| 构建命令（Build command） | 见下方命令 |
| 输出目录（Build output directory） | `public` |
| 环境变量 | `HUGO_VERSION` = `0.170.1` |
| Production branch | `main` |

构建命令（复制成一行）：

```bash
curl -fsSL https://github.com/sass/dart-sass/releases/download/1.108.2/dart-sass-1.108.2-linux-x64.tar.gz | tar -xz -C /tmp && export PATH="/tmp/dart-sass:$PATH" && hugo --gc --minify --cleanDestinationDir -b "$CF_PAGES_URL"
```

说明：

- Cloudflare 只会安装 Hugo 本体（extended），不会带新版 Dart Sass；
  镜像里自带的 1.62.1 与 Hugo 0.170 的嵌入式协议不兼容，所以命令里先下载
  Dart Sass 1.108.2 并加入 `PATH`。
- `-b "$CF_PAGES_URL"` 让每次部署（包括预览环境）使用自己的域名生成
  canonical / OG 链接。**绑定自定义域名后**，建议把这一项换成固定域名，
  例如 `-b "https://blog.example.com/"`。
- 主题是 submodule，Cloudflare 克隆仓库时会一起拉取；如果构建日志提示
  找不到主题，把命令开头加上 `git submodule update --init --recursive &&`
  即可。

## License

文章内容版权归作者所有；主题部分遵循其原有 GPL-3.0 许可。
