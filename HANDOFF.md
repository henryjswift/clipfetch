# HANDOFF.md

## 当前分支状态（重要）

- 当前检出 **`release`**（HEAD = `6181e90`），该分支**没有** main 上的两个新提交：`0776235`（移除 axios、request.js 改原生 XHR）、`246be8e`（nginx-product.conf 启用预压缩 + HANDOFF）。
- 因此从 `release` 构建出来的产物仍带 `vendor-axios` 51.44 kB、`index` 19.90 kB —— 用户本轮贴出的清单正是这个状态，不是打包配置失效。
- `frontend/nginx-product.conf` 只存在于 main 分支线，release 上没有此文件。

## 本轮目标

回答「还能不能进一步压缩」，并按用户要求生成适配的 `nginx.conf` 保存到 `frontend/` 目录。

## 结论：构建侧已到底，剩余收益在传输层

- `dash.mediaplayer.min` 783.52 kB / gzip 239.03 / br 197.55：dash.js 官方最小包，且只在 `VideoPlayer` 的 `mode === 'dash'`（NetMirror `.mpd`）时动态加载；再小只能换方案（后端 DASH→HLS 或换内核）。
- `vendor-hls` 374.05 kB / gzip 118.99：已是 hls.js light 构建。
- `vendor-vue` 106.43 kB / gzip 41.45：Vue 3 + vue-router 固有体积。
- 其余均为路由级懒加载分块（最大 `FtpDownloader` 53.74 kB）；首屏 JS 只加载 `index` + `vendor-vue` + `VideoView` + `app`。
- main 分支移除 axios 后首屏 JS 由约 210 kB 降到 160.6 kB（gzip 79.1 → 60.5 kB），**release 尚未同步**。

## 实际改动文件

- 新增 `frontend/nginx.conf`（完整 Windows 打包版配置，含事件/http/server 全段）：
  - `gzip_static on;` 命中构建产物预压缩副本；`gzip on;` + `gzip_types` 覆盖 json/js/css/svg，video/mp4、m3u8 不在其中，不影响流式播放；
  - `/api/` 反代（`proxy_buffering off`、`proxy_request_buffering off`、`client_max_body_size 0`、超时 3600s）；
  - `/ws` WebSocket 升级；`/assets/` 单条 `Cache-Control: public, max-age=2592000, immutable`；`index.html` 为 `no-cache`；SPA 回退与 50x 页；
  - 后端地址抽成 `upstream clipfetch_backend { server 127.0.0.1:8082; }`，注释说明历史部署目录里写的是 8081，只需改这一处。

## 验证命令与真实结果

- 用部署自带的 `D:\apk\clipfetch\nginx\nginx.exe`（nginx/1.30.5，`-V` 确认含 `--http_gzip_static_module`，无 brotli 模块）在临时前缀 `%TEMP%\cfdeploy` 下：
  - `nginx -t -p <prefix> -c conf/nginx.conf` → **syntax is ok / test is successful**（Exit 0）；
  - 真实启动后 `curl -H "Accept-Encoding: gzip" /assets/probe.js` → `200`，`Content-Encoding: gzip`，`Content-Length: 71`（原始 4200 字节，`.gz` 71 字节），`Cache-Control: public, max-age=2592000, immutable` 只有一条；
  - `curl /index.html` → `Cache-Control: no-cache`；
  - 验证后已 `nginx -s stop`，端口 80 无监听、无 nginx 进程残留。
- 未实测：真实 `dist` 下的压缩命中（临时前缀用的是探针文件）、`/api/`、`/ws` 反代（本机后端未运行）。

## 遗留事项与下一步

- `frontend/nginx.conf` 尚未提交（在 `release` 分支工作区，未跟踪）。
- 部署落地：拷到 `D:\apk\clipfetch\nginx\conf\nginx.conf`，确认 `upstream` 端口（8082 vs 8081）后 `nginx -t` → `nginx -s reload`；`D:\apk\clipfetch\dist` 需用新构建覆盖，否则仍是旧产物。
- 若要让 release 也去掉 axios：把 main 的 `0776235` cherry-pick 过来（`246be8e` 依赖 `nginx-product.conf`，release 无该文件，需跳过或改成同步本轮的 `nginx.conf`）。
- 前几轮遗留：axios→XHR 请求层未实测 blob 下载 / FTP 上传进度 / 401 自动刷新；后端错误账号登录返回 500 + text/plain 空 body 的既有问题待排查；dev 服务仍在 5173 运行。
