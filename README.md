# CYWL01 工具站

两个工具官网（InfoCard / VideoCC）+ 主页的静态站点。所有页面为纯静态 HTML，可部署到任意静态托管平台。

## 目录结构

```
./
├── index.html                主页
├── infocard.html             InfoCard 官网
├── videocc.html              VideoCC 官网
├── 404.html                  404 页面
├── favicon.svg               站点图标
├── robots.txt
├── sitemap.xml
├── assets/
│   ├── fonts/                共用字体（SIL OFL 1.1）
│   └── img/                  共用图片（含 og-card.png 分享图）
├── .nojekyll                 GitHub Pages 跳过 Jekyll 构建
└── build/                    本地工作目录（构建脚本、缓存与备份，约 470 MB，不参与部署）
```

## 本地预览

字体通过相对路径加载，`file://` 协议下浏览器会拦截字体请求。请使用本地服务器：

```bash
python -m http.server 8000
```

然后访问 http://localhost:8000/

## 部署（三步）

### 第 1 步：域名

当前已设置为 GitHub Pages 用户站点地址 `cywl01.github.io`，无需再替换。

日后若更换域名（例如买了独立域名），需全局替换所有文件里的旧域名 `cywl01.github.io`，涉及三个 HTML 的 canonical / OG / JSON-LD / twitter 标签、`robots.txt`、`sitemap.xml`。

### 第 2 步：上传

**当前方式（GitHub Pages）**：本仓库即 `CYWL01.github.io`，把改动提交推送到 `main` 分支即可，Pages 会自动发布。`build/` 与 `.workbuddy/` 无需上传（已被 `.gitignore` 排除）。

**若改用其他平台**（EdgeOne Pages / Vercel / Cloudflare Pages）：把发布目录上传到平台即可，根目录的 `.nojekyll`、`404.html`、`robots.txt`、`sitemap.xml` 都要一起带上。

确认平台已启用 HTTPS。若平台默认给二级域名（如 `xxx.pages.dev`），可用它先跑通，再绑定自定义域名并重跑第 1 步。

### 第 3 步：提交搜索引擎

部署完成、域名可访问后，到以下平台验证站点归属并提交 `sitemap.xml`（地址 `https://你的域名/sitemap.xml`）：

| 平台 | 地址 | 说明 |
|---|---|---|
| 百度搜索资源平台 | ziyuan.baidu.com | 国内收录主入口，验证后提交 sitemap + 主动推送 |
| Google Search Console | search.google.com/search-console | 全球搜索，验证后提交 sitemap，用「网址检查」请求抓取 |
| Bing Webmaster Tools | www.bing.com/webmasters | 支持 IndexNow，收录最快 |
| 搜狗 / 360 站长 | zhanzhang.sogou.com / zhanzhang.so.com | 可选补充 |

新站收录通常需要 1–4 周，获得排名需 2–6 个月。可用 IndexNow 加速 Bing/Yandex 收录，百度用「主动推送」加速。

## SEO 已实现项

- `title` / `description`（67–89 字）/ `canonical`
- Open Graph 与 Twitter Card（含 `og:image` 分享图）
- JSON-LD 结构化数据：首页 WebSite + ItemList，工具页 SoftwareApplication
- 语义化标签：`header` / `nav` / `main` / `section` / `article` / `footer`
- `robots.txt` / `sitemap.xml` / 自定义 404
- 性能优化：字体共用缓存 + preload、内联 SVG 界面示意（无位图截图）、gzip 后 HTML 更小
- 明暗切换偏好存于 `localStorage` 的 `cywl-theme` 键

后续可补充：各工具页的 FAQ 与功能对比表、GitHub 仓库 README 中加官网链接（高质量外链）。

## 主题与字体

- 三个页面均支持明暗切换，右下角置顶置底按钮跟随主题色。
- 共用字体：Noto Sans SC（中文）+ Inter（西文），均遵循 SIL Open Font License 1.1。
- 字体许可全文见各 HTML 的 `<style>` 开头注释。
