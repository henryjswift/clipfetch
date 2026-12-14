# HANDOFF.md

## 本轮目标

把 `release` 分支的本地变动（`frontend/nginx.conf` 补充运行时 gzip 配置）提交并推送到 `github/release`。

## 当前分支状态

- `release`（本轮提交后 HEAD 更新）：`frontend/nginx.conf` 为生产实际部署配置 + gzip；有 hls/dash 精简（`6181e90`）；**没有** main 的 axios 移除 `0776235` 与 `6086532`。
- `main`：axios 移除（`0776235`）、nginx 预压缩（`246be8e`）、nginx.conf 换生产配置并删除 `nginx-product.conf`（`6086532`）。
- 两分支的 `frontend/nginx.conf` 当前内容已一致（同为 blob `130b625`）；区别是 main 删除了 `frontend/nginx-product.conf`（release 从未有过该文件）。

## 实际改动文件

- `frontend/nginx.conf`：在 http 段新增运行时 gzip
  - `gzip on; gzip_vary on; gzip_min_length 1024; gzip_comp_level 6; gzip_proxied any;`
  - `gzip_types text/plain text/css text/javascript application/javascript application/x-javascript application/json application/xml image/svg+xml font/woff font/woff2;`
  - 其余保持生产实况：`root ../dist`、`/api/` 与 `/ws` 反代 `127.0.0.1:8081`、超时 3600s、`proxy_buffering off`、静态资源 30d 缓存、SPA 回退、50x。

## 验证与真实结果

- 用部署自带 `D:\apk\clipfetch\nginx\nginx.exe`（1.30.5）+ 真实 `mime.types`，在临时前缀执行 `nginx -t -p <prefix> -c conf/nginx.conf` → **test is successful**（Exit 0）。
- 未启动服务实测压缩效果；配置用的是运行时 `gzip`，构建产物里的 `.gz` 副本不会被命中（若加 `gzip_static on;` 可省 CPU，本轮未改）。

## 遗留事项与下一步

- `release` 仍缺 axios 移除提交 `0776235`（首屏 JS 少约 51 kB），需要时 cherry-pick。
- `main` 上 `frontend/nginx-product.conf` 已删除，但 `frontend/Dockerfile` 第 12 行仍 `COPY` 该文件、`docker-compose-product.yml` 的 frontend 服务构建会失败，待用户决定 Docker 路线（恢复文件 / 清理 Docker 相关 / 另建容器专用 conf）。
- 部署目录 `D:\apk\clipfetch\nginx\conf\nginx.conf` 与本文件内容需人工同步后 `nginx -t` + `nginx -s reload`；`D:\apk\clipfetch\dist` 仍是旧构建，需重新 `npm run build` + 拷贝。
- 早前遗留：axios→XHR 请求层未实测 blob 下载 / FTP 上传进度 / 401 自动刷新；后端错误账号登录返回 500 + text/plain 空 body 待排查；dev 服务仍在 5173 运行。
