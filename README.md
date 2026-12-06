# CYWL01 工具站

两个工具官网（InfoCard / VideoCC）+ 主页的静态站点。所有页面为纯静态 HTML，可部署到任意静态托管平台。

## 目录结构

```
./
├── index.html                主页
├── infocard.html             InfoCard 官网
├── videocc.html              VideoCC 官网
├── 404.html                  404 页面
├── README.md                 本文件（维护约定）
├── favicon.svg               站点图标（红底白 C，主页与 404 使用）
├── favicon.ico               兜底图标（32×32，apple-touch-icon 与老浏览器）
├── icon-infocard.svg         InfoCard 标签页图标（蓝底品牌 mark）
├── icon-videocc.svg          VideoCC 标签页图标（绿底品牌 mark）
├── robots.txt
├── sitemap.xml
├── .gitignore / .cfignore / .vercelignore   忽略 build/ 与本地工作文件
├── assets/
│   ├── fonts/                共用字体（SIL OFL 1.1）
│   └── img/                  共用图片（含 og-card.png 分享图）
├── .nojekyll                 GitHub Pages 跳过 Jekyll 构建
└── build/                    本地工作目录（构建脚本与临时截图，不参与部署，体积随缓存增长）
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

- `title` / `description`（69–89 字）/ `canonical`
- Open Graph 与 Twitter Card（含 `og:image` 分享图）
- JSON-LD 结构化数据：首页 WebSite + ItemList，工具页 SoftwareApplication
- 语义化标签：`header` / `nav` / `main` / `section` / `article` / `footer`
- `robots.txt` / `sitemap.xml` / 自定义 404
- 性能优化：字体共用缓存 + preload、内联 SVG 界面示意（无位图截图）、gzip 后 HTML 更小
- 明暗切换偏好存于 `localStorage` 的 `cywl-theme` 键

后续可补充：各工具页的 FAQ 与功能对比表、GitHub 仓库 README 中加官网链接（高质量外链）。

## 主题与字体

- 四个页面均支持明暗切换（404 用右上角圆形按钮，三个主页面用右下角置顶置底按钮），主题色跟随。
- 共用字体：Noto Sans SC（中文）+ Inter（西文），均遵循 SIL Open Font License 1.1。
- 字体许可全文见各 HTML 的 `<style>` 开头注释。


## 维护约定（改动前必读）

这份文件同时约束人和 AI。历史上的问题是：页面被整段覆盖回旧版本后，已修掉的死链、死 CSS、未用图标又复活了。以下条款是判定标准，不是建议。

**0. 不要用历史版本覆盖整页。** 改动请基于当前 `main` 的 `index.html` / `infocard.html` / `videocc.html`，不要把旧备份整段粘回来。改完必须跑文末自检。

**1. 页面与依赖**
- 全站只有 4 个页面：`index.html`（home）、`infocard.html`、`videocc.html`、`404.html`。URL 路径就是根目录这几个文件，不要再造子目录，也不要做旧路径跳转页。
- 纯内联 CSS/JS，不引入外部 CSS、JS、图标库或位图截图。界面示意用内联 SVG 画。
- `data-page` 固定为 `home` / `infocard` / `videocc`；主题键统一 `cywl-theme`。

**2. 样式与标记必须对应**
- `<style>` 里的每条规则，必须在同一文件的 `class="..."` 中出现；`class="..."` 里用到的类，样式也应存在。
- 唯一例外：`in`、`show` 是 JS 用 `classList.add/toggle` 动态加的，不写在标记里，**不能当死代码删掉**。
- 改版时把旧组件样式一起删，不要“留着以后可能用”。确实要预留组件，就在同一次改动里把标记带上。
- 不要整段粘贴 CSS：同一份规则或同一组主题变量在一个文件里只能出现一次（首页历史上出现过 3 份相同的浮层配色块和 2 份基础 reset）。

**3. SVG 图标按需保留**
- 每页一个 sprite（`<svg class="*-sprite">`），symbol 只保留被 `<use href="#id">` 引用的；增删图标必须成对。
- 目前 InfoCard 页 11 个、VideoCC 页 5 个 symbol，首页无 sprite。

**4. 页脚外链白名单（只能用这些）**
- 站内：`index.html`、`infocard.html`、`videocc.html`
- 站外：`https://github.com/CYWL01`、`/CYWL01/InfoCard`、`/CYWL01/VideoCC`、`/CYWL01/InfoCard/releases`、`/CYWL01/VideoCC/releases`、`/CYWL01/InfoCard/blob/main/LICENSE-MIT`、`/CYWL01/VideoCC/blob/master/LICENSE`
- **禁止再用**：`https://github.com/CYWL01/releases`（用户级无发布页，404）、`https://github.com/CYWL01#license`（个人主页无 README，锚点不存在）。

**5. 版权行按页归属，不串场**
- 首页 `cfoot-meta`：只写 `© 2026 CYWL01 · 工具与内容仅供个人免费使用 · 字体：Noto Sans SC / Inter（SIL OFL 1.1）`。
- 404 页 `foot`：只写同一句基础版权行，不带任何产品许可。
- InfoCard 页：上面这句 + `InfoCard 采用 MIT 或 Apache-2.0 双许可。`
- VideoCC 页：上面这句 + `VideoCC 采用自定义许可（个人免费，禁止售卖与收费分发）。`
- 不要在某一页提另一个产品的许可，也不要再写“双许可；VideoCC …”这种合并句。

**6. 文案三处同步**
- 工具页改 `description` 时，`<meta name="description">`、`<meta property="og:description">`、JSON-LD 的 `description` 三处必须同一份文字，字数控制在 60–90 字（现为 73 / 69 字）。
- 首页 `meta` 与 `og:description` 同文（89 字）；JSON-LD 的 `WebSite.description` 是站点简介，与它们不同属正常，不要强行统一。
- 版本号出现在 title 之外的地方要一起改：Hero 按钮、`hero-meta`、`dl-name`、`dl-info`。

**7. 标签页图标（favicon）按页归属，四页各用各的**
- 标签页图标只由 `<head>` 里的 `<link rel="icon">` 决定，跟页面内的 logo、`.brand-mark` 无关。历史上四页共用一句 `favicon.svg`，结果 InfoCard 和 VideoCC 的标签页全都显示红底白 C 的站点标。
- 归属固定为：`index.html`、`404.html` → `favicon.svg`；`infocard.html` → `icon-infocard.svg`；`videocc.html` → `icon-videocc.svg`。每页再加一行 `<link rel="apple-touch-icon" href="favicon.ico">`。
- 三个图标文件里的造型必须直接取自页面已有的品牌图形（InfoCard 的方框 + 竖条 + 亮点、VideoCC 的双胶片 + 字幕线），底色分别用品牌色 `#007AFF`、`#1f754f`，站点标用 `#c1121f`。**不要新设计图形，也不要让三页再指向同一个文件。**
- SVG 图标是 64×64 的圆角底（两个品牌图标 `rx=14`，站点标 `rx=16`），图形本身居中；改图标时 href 的 `?v=` 必须递增（现在是 `?v=2`），否则浏览器和 GitHub Pages CDN 会继续用旧缓存，线上看着像没改。
- 标签页仍显示旧图标时，先无痕窗口或硬刷新（Ctrl+F5）再看，不要直接判定部署失败。

**8. 资源**
- `assets/fonts/`：`cywl-sans-sc.woff2`、`cywl-sans.woff2`，四页共用（index / infocard / videocc / 404），通过相对路径加载（`file://` 打开会被浏览器拦字体，用本地服务器预览）。
- `assets/img/`：只保留 `og-card.png`，仅用于 `og:image` / `twitter:image`，页面上不显示。
- 首页工具卡标题结构固定为 `h3 > span.tool-logo + span.tool-name`，徽标底色取 `--logo-bg`，不要退回纯文本标题。

**9. 提交前自检（全部要过）**
```powershell
# 花括号配平
foreach ($f in "index.html","infocard.html","videocc.html","404.html") {
  $t = Get-Content $f -Raw
  "$f {0}/{1}" -f ([regex]::Matches($t,'\{')).Count, ([regex]::Matches($t,'\}')).Count
}
# 死链：应输出 0
Select-String -Path *.html -Pattern 'CYWL01/releases"|CYWL01#license'
# 图标归属：四页应各不相同，且都不是同一个 href
Select-String -Path *.html -Pattern 'rel="icon"' | ForEach-Object { "$($_.Filename): $($_.Line.Trim())" }
# 未引用图标：应输出空
#   取 <symbol id="x"> 集合与 <use href="#x"> 集合做差集
# 死 CSS：应输出空
#   <style> 里的 .xxx 若在同文件 class="..." 中找不到，且不是 in/show，就是死代码
# 反向：标记里用了却没有规则的类，也应输出空
# 未引用变量：应输出空（定义了却没被 var(--x) 引用的自定义属性）
foreach ($f in "index.html","infocard.html","videocc.html") {
  $t = Get-Content $f -Raw
  $css = ([regex]::Matches($t,'(?s)<style[^>]*>(.*?)</style>') | ForEach-Object { $_.Groups[1].Value }) -join "`n"
  $css = [regex]::Replace($css,'(?s)/\*.*?\*/','')
  [regex]::Matches($css,'(--[\w-]+)\s*:') | ForEach-Object {
    $v = $_.Groups[1].Value
    if (([regex]::Matches($t,'var\(\s*' + [regex]::Escape($v) + '\s*[,)]')).Count -eq 0) { "$f $v" }
  }
}
```
本地预览 `python -m http.server 8000`，桌面 1440 与窄屏 700 各看一遍再推。