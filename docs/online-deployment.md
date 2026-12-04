# 在线部署：GitHub Pages + Cloudflare 源站方案

zashboard-rev 的在线地址架构：

```
用户浏览器 → Cloudflare 边缘节点（自有域名，橙云代理）
                → 源站：GitHub Pages（gh-pages 分支，静态文件）
```

- **源站**：GitHub Pages 托管 `gh-pages` 分支（全字体完整构建），零成本、随 CI 自动更新
- **入口**：自有域名挂在 Cloudflare，代理（橙云）到 GitHub Pages，负责 TLS 终止与边缘缓存

## 一、启用 GitHub Pages

1. 仓库 **Settings → Pages**
2. Source 选择 **Deploy from a branch**
3. Branch 选择 `gh-pages`，目录 `/ (root)`，保存
4. 等几分钟，默认地址即可访问：<https://86dvin.github.io/zashboard-rev/>

> 构建使用相对路径（vite `base: './'`），子路径部署无需任何额外配置。
> 每次 push 到 `main`，`deploy.yml` 会自动重新部署 `gh-pages` 分支，Pages 随之更新。

## 二、绑定自定义域名（Cloudflare 侧）

前提：域名 DNS 托管在 Cloudflare。

1. **添加 GitHub 域名验证 TXT 记录**（GitHub 现在要求新域名先验证所有权，防止 dangling CNAME 劫持）：
   - 类型 `TXT`，名称 `_github-pages-challenge-86dvin.<你的域名>`
   - 内容在 **Settings → Pages → Custom domain** 填入域名后由 GitHub页面给出
   - TXT 记录不受橙云影响，可保持默认
2. **添加 CNAME 记录**：
   - 名称 `board`（或任意子域），目标 `86dvin.github.io`
   - **先保持灰云（DNS only）**，让 GitHub 完成域名检查并自动签发 Let's Encrypt 证书
3. **Settings → Pages → Custom domain** 填入 `board.<你的域名>`，等待 DNS check 通过、"Enforce HTTPS" 变为可用后勾选
4. 确认证书签发后，把 CNAME 记录切回**橙云（Proxied）**
5. Cloudflare **SSL/TLS** 模式设为 **Full (strict)**
   - GitHub Pages 对自定义域做 SNI，持有该域的 Let's Encrypt 证书，Full (strict) 可正常通过校验
   - 不要用 Flexible（回源走 HTTP，会造成重定向循环）

## 三、让 CI 自动写入 CNAME 文件

在 **Settings → Secrets and variables → Actions → Variables** 添加：

- 名称 `CNAME_DOMAIN`，值 `board.<你的域名>`

`deploy.yml` 中的 "Add custom domain CNAME" 步骤检测到该变量后，会自动把域名写入 `gh-pages` 分支的 `CNAME` 文件（仅全字体的 `gh-pages` 主分支，其余 `gh-pages-*` 下载分支不受影响）。删除该变量即可回退到默认 `github.io` 地址。

## 四、注意事项与坑

1. **重定向循环**：GitHub Pages 的 "Enforce HTTPS" 与 Cloudflare 的 "Always Use HTTPS" 只开一个（建议 Cloudflare 侧开启，GitHub 侧可不勾）。
2. **http 面板场景**：HTTPS 页面连接局域网 `http://` 后端会被浏览器 mixed content 拦截。原项目为此提供过 http 在线实例。若需要，可在 Cloudflare 关闭 "Always Use HTTPS" 并将 SSL 模式设为 Flexible，用 `http://board.<你的域名>` 访问 http 版面板（仅建议自用，不对外）。
3. **大陆可达性**：`github.io` 在大陆经常不可达；自定义域名 + Cloudflare 代理后走 CF 边缘可达性明显更好（免费版 CF 对大陆仍非专线，如需更稳可再叠加其他 CDN 或直接换 Cloudflare Pages/EdgeOne 托管，源码无需改动）。
4. **PWA**：Service Worker 与缓存按 origin 隔离，`github.io` 与自定义域名是两个独立 origin，互不冲突；升级面板后记得刷新。
5. **缓存策略**：静态资源文件名带 hash，可在 Cloudflare 对 `/_assets/*` 设长缓存；`index.html` 与 `manifest.webmanifest` 保持短缓存，避免面板升级后旧缓存滞留。
6. **源站限流**：GitHub Pages 无带宽硬限制（软性 100GB/月），CF 缓存命中后基本不会触达。
