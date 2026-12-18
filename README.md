# IPcheck

基于 Cloudflare Workers 的单页 IP 检测面板。Worker 读取 Cloudflare 的边缘地理信息并注入页面，页面在访客浏览器端完成 IP 归属展示、风控检测、延迟测速与浏览器指纹识别。

## 文件说明

- `worker.js`：可直接部署的版本。已修复浏览器端 Babel 默认转换模式导致的白屏问题，JSX 预编译为经典模式。
- `wrangler.toml`：Wrangler 部署配置。

## 部署方式

### 方式一：Cloudflare Workers

1. 登录 Cloudflare 控制台，进入 Workers 和 Pages。
2. 创建 Worker，把 `worker.js` 的内容粘贴进在线编辑器。
3. 部署后访问生成的 `workers.dev` 地址即可。

### 方式二：Cloudflare Pages 高级模式

把 `worker.js` 改名为 `_worker.js`，放进 Pages 项目的输出目录，通过 Git 集成部署。

## 功能

- IP 归属：国家、城市、运营商、ASN、机房代码、协议与 TLS 版本
- 风控检测：调用 `api.ipapi.is` 展示代理、VPN、数据中心等标签及信誉分
- 延迟测速：通过加载各站点图标估算访问延迟
- 浏览器指纹：User Agent、GPU、CPU 核心、内存、屏幕参数、Canvas 哈希等

## 注意事项

- 页面仍从 `cdn.tailwindcss.com`、`unpkg.com`、`fonts.googleapis.com` 加载样式与 React 运行时；在中国大陆访问可能不稳定。
- 风控与 IP 归属依赖第三方接口 `api.ipapi.is`、`myip.ipip.net`、`ipapi.co`、`ipify.org`，其可用性与跨域策略由对方决定。
- 官方已不推荐在生产环境使用 Tailwind Play CDN 和浏览器端 Babel，本发布版已消除 Babel 问题，Tailwind 仍走 CDN。

## 许可

未指定许可，使用前请自行确认原作者授权。
