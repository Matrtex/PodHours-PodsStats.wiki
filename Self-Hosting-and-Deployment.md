# 本地预览、GitHub Pages 与自有服务器部署指南

PodHours 网页版和公开排行榜共用一个极简轻量的 Python WSGI 服务（`server/leaderboard.py`）：`server/web/` 存放全部前端资源与 1,777 款设备目录，后端同时托管静态站点与 `/api/` 接口，公开排行榜仅将昵称与聚合分钟数存入本地单个 SQLite 数据库。

> **非商用提醒**：个人学习、家庭内网、科研或非营利自托管完全免费；**严禁**将本服务部署为商业网站、收费 SaaS、广告变现站点或企业生产服务，详见 [隐私白皮书与非商用许可](Privacy-and-License)。

---

## 一、本地 10 秒零污染预览

只需本机安装 **Python 3.11+**，在仓库根目录执行一行命令，浏览器打开 `http://127.0.0.1:8765/` 即可完整体验（自动在系统临时目录创建 SQLite 库，退出即销毁，不污染仓库）：

```bash
python -c "from pathlib import Path; from tempfile import TemporaryDirectory; from wsgiref.simple_server import make_server; from server import leaderboard; tmp = TemporaryDirectory(prefix='podhours-'); leaderboard.DATABASE = Path(tmp.name) / 'leaderboard.sqlite3'; leaderboard.initialize(); make_server('127.0.0.1', 8765, leaderboard.application).serve_forever()"
```

---

## 二、GitHub Pages 免服务器静态托管（推荐）

仓库内置了完整的静态导出脚本与 GitHub Pages 自动部署工作流，适合零服务器运维托管在线工作台：

- **构建脚本**：`tools/build_pages.py` 会将 `server/web/` 全套资源复制到目标目录，自动为 Clean URL（`/import`、`/report`、`/catalog`、`/tools`、`/leaderboard`、`/downloads`）生成实体入口页与 `404.html`，按目标 `base_path`（项目子路径 `/PodHours-PodsStats` 或自定义域名根路径 `/`）改写站内路径，并同步更新 `canonical` 与 `sitemap.xml`（启用内容哈希资产前缀防缓存撕裂）。
- **自动部署工作流**：`.github/workflows/pages.yml` 在网页前端改动或发版时，使用官方 `configure-pages` + `deploy-pages` 自动发布。

### 自定义域名与排行榜后端协同（以 `podhours.daipai.dev` 为例）

当静态站点托管在 GitHub Pages，而公开排行榜需要独立 API 后端时，支持两种方案：

| 方案 | 架构方式 | 适用场景与说明 |
| --- | --- | --- |
| **方案 B（推荐 · Cloudflare 免费版直出）** | 主域名 `podhours.daipai.dev` CNAME 指向 `matrtex.github.io`；另建一级子域 `podhours-api.daipai.dev` 指向自建 VPS（注意 Cloudflare 免费通用 SSL 仅覆盖一级子域 `*.daipai.dev`）。VPS 上的 `server/leaderboard.py` 配置 `PODHOURS_CORS_ORIGINS` | 网页与新版桌面端检测到同源 `/api/` 返回 `404/405` 时自动无缝切至 `https://podhours-api.daipai.dev`，无需额外付费 Worker 或规则 |
| **方案 A（路径分流 · 旧版客户端零感知）** | 保留 `podhours.daipai.dev` 指向 GitHub Pages，通过 Cloudflare Origin Rule / Worker 将 `/api/*` 与 `/healthz` 请求按路径回源到 `podhours-api.daipai.dev` | 旧版硬编码同源地址的桌面客户端无需升级即可继续访问排行榜 |

本地测试自定义域名构建：

```bash
python tools/build_pages.py \
  --output _site \
  --site-origin https://podhours.daipai.dev \
  --api-origin https://podhours.daipai.dev \
  --api-fallback https://podhours-api.daipai.dev
```

---

## 三、部署到自有 Linux 服务器（systemd + Gunicorn + 反代）

### 1. 准备目录与虚拟环境

将仓库的 `server/leaderboard.py`、`server/releases.py`、`server/requirements.txt` 与整个 `server/web/` 目录同步到服务器（例如 `/opt/podhours-leaderboard/`）：

```bash
cd /opt/podhours-leaderboard
python3 -m venv .venv
.venv/bin/python -m pip install --require-hashes --only-binary=:all: -r requirements.txt
chmod -R a+rX /opt/podhours-leaderboard/web
```

### 2. 配置 systemd 守护进程

使用仓库自带模板 `server/podhours-leaderboard.service`（默认 SQLite 位于 `/var/lib/podhours-leaderboard/leaderboard.sqlite3`），在 `/etc/podhours-leaderboard.env` 中配置监听地址与可选跨域白名单：

```bash
sudo cp server/podhours-leaderboard.service /etc/systemd/system/
cat <<'EOF' | sudo tee /etc/podhours-leaderboard.env
PODHOURS_BIND=127.0.0.1:8767
# 如需允许 GitHub Pages 跨域调用榜单 API，可按需取消注释：
# PODHOURS_CORS_ORIGINS=https://podhours.daipai.dev
EOF
sudo systemctl daemon-reload
sudo systemctl enable --now podhours-leaderboard
```

校验本机端口健康检查：

```bash
curl -fsS http://127.0.0.1:8767/healthz
# 正常返回: {"status": "ok"}
```

> **安全建议**：切勿直接对公网暴露 `8767` 端口；若反代运行在 Docker 容器中访问宿主机，请将 `PODHOURS_BIND` 改为 Docker 网桥宿主机 IP（例如 `172.18.0.1:8767`）。

### 3. 配置 HTTPS 反向代理

#### Caddy（自动签发 HTTPS 证书）

```caddyfile
podhours.example.com {
    encode zstd gzip
    request_body {
        max_size 1KB
    }
    reverse_proxy 127.0.0.1:8767
}
```

#### Nginx

```nginx
server {
    listen 443 ssl http2;
    server_name podhours.example.com;

    # 填入你的 SSL 证书路径
    # ssl_certificate     /etc/letsencrypt/live/podhours.example.com/fullchain.pem;
    # ssl_certificate_key /etc/letsencrypt/live/podhours.example.com/privkey.pem;

    client_max_body_size 16k;

    location / {
        proxy_pass http://127.0.0.1:8767;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

---

## 四、上线巡检与不停机 SQLite 热备

### 上线接口核验

```bash
curl -fsS https://podhours.example.com/healthz
curl -fsS https://podhours.example.com/api/v2/periods
curl -fsS https://podhours.example.com/api/v2/board/month
curl -fsSI https://podhours.example.com/
```

确认规则：
- `/healthz` 返回 `{"status": "ok"}`，周 / 月 / 年榜与 `/api/v2/insights` 均返回合法 JSON；
- 静态资源携带 `ETag` 与条件缓存，二次验证返回 `304`；
- 排行榜接口、健康检查与错误响应固定附带 `Cache-Control: no-store`。

### 不停机热备 SQLite 榜单数据库

升级程序文件时**切勿删除 `/var/lib/podhours-leaderboard/`**。可使用 SQLite 在线备份命令安全导出并自检：

```bash
db=/var/lib/podhours-leaderboard/leaderboard.sqlite3
sudo install -d -m 0700 /var/backups/podhours
backup=$(sudo mktemp /var/backups/podhours/leaderboard-XXXXXXXX.sqlite3)
sudo sqlite3 -readonly "$db" '.timeout 5000' ".backup '$backup'"
sudo sqlite3 -readonly "$backup" 'PRAGMA quick_check;' 'SELECT COUNT(*) FROM all_entries;'
```
