# TZ资源 · tjkzt.eu.cc 部署说明

静态网站 + 免费托管，域名 `tjkzt.eu.cc` 解析过去即可访问，全程零服务器成本。

## 一、网站文件

`personal-site/` 目录就是全部网站：

```
index.html        首页
about.html        关于
projects.html     项目
blog.html         文章
campus-run.html   TZ校园跑详情页
express.html      快递取件详情页
download.html     下载页
contact.html      联系
style.css         共用样式
downloads/        APK 文件（上线前放入）
README.md         本文件
```

## 二、托管平台（三选一，全部免费）

| 平台 | 特点 |
|------|------|
| GitHub Pages | 最简单，推代码自动发布 |
| Cloudflare Pages | 全球 CDN，速度快 |
| Vercel / Netlify | 支持自动构建，以后换 Hugo/Astro 更方便 |

### 方案 A：GitHub Pages（推荐，最快）

1. 注册 GitHub，新建仓库 `tjkzt`（仓库名随意，名字只影响临时域名）。
2. 推送代码：

```bash
cd personal-site
git init
git add .
git commit -m "TZ资源 站点初始化"
git branch -M main
git remote add origin https://github.com/你的用户名/tjkzt.git
git push -u origin main
```

3. 仓库 Settings → Pages → Source 选 `main` 分支，保存等 1 分钟，
   临时地址 `https://你的用户名.github.io/tjkzt/` 可访问。

### 方案 B：Cloudflare Pages

Workers & Pages → Create → Pages → Connect to Git → 选仓库，
构建设置留空、输出目录 `/`，部署后在 Custom domains 添加 `tjkzt.eu.cc`。

## 三、接入 tjkzt.eu.cc（eu.cc 免费域名）

`tjkzt.eu.cc` 是 eu.cc 的二级子域名，在 eu.cc 会员后台管理 DNS。
在 DNS 管理里添加一条记录：

**接入 GitHub Pages：**

```
类型: CNAME
主机: tjkzt（或 @，取决于 eu.cc 后台的主机记录填写方式）
值:   你的用户名.github.io
```

**接入 Cloudflare Pages：**

```
类型: CNAME
主机: tjkzt
值:   <Pages 分配的域名，如 xxx.pages.dev>
```

注意：GitHub Pages 强制 HTTPS，eu.cc 默认不提供证书的话，
Cloudflare Pages 会自动为自定义域名签发证书，接入更顺滑，
建议优先 Cloudflare Pages；如果用 GitHub Pages，
需确认 eu.cc 后台支持 CNAME 且不拦截 HTTP→HTTPS 跳转。

## 四、验证

```bash
nslookup tjkzt.eu.cc
curl -I https://tjkzt.eu.cc
```

返回 200 即成功。DNS 生效一般几分钟到几小时。

## 五、APK 上传

把构建好的 APK 放进 `downloads/`：

```
personal-site/downloads/tz-campus-run-2.0.0.apk
personal-site/downloads/tz-express-1.2.0.apk
```

GitHub 仓库要单独开 Releases 上传大文件（避免仓库体积膨胀）：
仓库 Releases → 上传 APK → 把链接替换 `download.html` 里的本地路径。
Cloudflare Pages 单文件限 25MB，注意 APK 大小。

## 六、以后升级

- 多页面：文件名即 URL，直接加文件
- 博客生成器：换 Hugo / Astro，构建产物仍是静态文件，同样推这些平台
- 性能：静态站基本零维护，必要时加缓存头即可
