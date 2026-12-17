# php-server · 简易 PHP 服务器 / 文件管理器

基于 **Python + Flask** 的轻量级 PHP 运行环境与文件管理器，界面仿 **宝塔面板** 风格（绿色主题）。
通过 `php-cgi` 以 CGI 模式真实执行 PHP（兼容 PHP 7.0+），并提供完整的文件管理（新建 / 上传 / 下载 / 编辑 / 删除 / 重命名 / 复制 / 移动）。

> 仓库：https://github.com/ldpc520/php-server
> 已打包为 Docker 镜像，可一键部署：`ken01982/php-server`

---

## 功能

- **文件管理**：新建文件/文件夹、上传（文件+文件夹）、下载（多选打包 zip）、在线代码编辑、删除、重命名、复制、剪切、粘贴、移动；列表/网格双视图、面包屑、多选、右键菜单。
- **PHP 执行**：CGI 模式调用 `php-cgi` 真实运行 `.php`，正确解析 `Status` / `Set-Cookie` / `Content-Type` 等响应头。
- **静态部署**：HTML/CSS/JS/图片等直接服务；目录默认首页优先级为 `index.html` → `index.php` → `index.htm`。
- **宝塔风格 UI**：绿色主调、左侧纯文字菜单（网站 / 文件 / 计划任务）、下拉式工具栏（新建 / 上传下载）。
- **跨平台**：Windows（php-cgi.exe）、Linux、Docker（容器内 `/usr/bin/php-cgi`）均自动探测。
- **多站点（宝塔式）**：左侧「网站」里添加站点，填域名或 IP 加端口（如 `192.168.1.100:8081`，不写端口自动分配空闲端口），根目录留空时自动生成带端口的目录（如 `192.168.1.100_8081`）。每个站点独立目录 + 独立端口，PHP 版本可在站点列表里下拉切换，删除站点时可选择连目录一起删。配置持久化在 `data/sites.json`，重启自动恢复。Docker 部署需提前映射站点端口段（compose 已预置 8080-8090，添加站点时端口选这个范围）。
- **文件分享直链**：任意文件生成匿名直链（随机 token，可设过期、可撤销），文本/图片浏览器内预览，其余按附件下载；分享的 HTML 带 `Content-Security-Policy: sandbox` 隔离，脚本无法借登录态调用面板接口。
- **计划任务**：定时执行 Shell / PHP 脚本 / 访问 URL / 备份网站，可查看执行日志与下次运行时间。
- **压缩/解压与权限**：在线 zip 打包、解压（防 zip slip），查看/修改文件属性与权限（chmod）。
- **版本检测**：后台自动检测 GitHub 仓库新版本并提示升级。
- **登录验证**：首次打开需创建管理员账号（密码至少 8 位），管理面板与接口需登录，同 IP 连续失败 5 次锁定 10 分钟；部署的站点本身公开访问。账号数据持久化，重启不丢失。
- **敏感文件保护**：站点公开访问自动拦截数据库、密钥、`.env`、`config.ini`、`.sql`/`.zip` 备份、`.log` 等敏感文件及整个 `data/` 目录，后台登录后管理不受影响。
- **数据持久化**：文档根 `/www` 通过 Docker 卷持久化，上传/修改的文件在重启、重建容器、重拉镜像后都不丢失。

---

## 目录结构

```
php-server/
├── app.py                 # Flask 主程序（路由 + PHP 执行引擎）
├── config.py              # 配置与 php-cgi 自动探测（跨平台）
├── requirements.txt       # Python 依赖（Flask）
├── start_server.bat       # Windows 一键启动
├── entrypoint.sh          # 容器入口：首次空卷时初始化默认站点
├── templates/             # 页面模板
├── static/                # 前端 CSS / JS
├── www/                   # 文档根（部署的站点文件，含宝塔风格默认 index.html）
├── Dockerfile             # Docker 镜像构建
├── docker-compose.yml     # 本地编排（命名卷持久化）
├── .github/workflows/     # 推送 GitHub 后自动构建并推送 Docker Hub
└── build.bat / build.sh   # 本地手动构建推送脚本
```

---

## 快速开始（Docker）

```bash
# 方式一：docker run（php_www 持久化网站文件，php_data 持久化账号和站点配置，8080-8090 是多站点端口段）
docker run -d -p 5000:5000 -p 8080-8090:8080-8090 -v php_www:/www -v php_data:/data --name php-server ken01982/php-server:latest

# 方式二：docker compose（已内置命名卷 php_www）
docker compose up -d
```

访问：
- 管理后台：`http://localhost:5000/`（左侧菜单：网站 / 文件 / 计划任务）
- 添加的站点：`http://localhost:站点端口/`，例如添加 `127.0.0.1:8081` 后访问 `http://localhost:8081/`
- 运行 PHP：把 `.php` 文件放进站点目录，用站点端口访问，如 `http://localhost:8081/你的文件.php`

> **首次访问需初始化账号**：打开 `http://localhost:5000/` 会跳转到创建账号页，设置用户名/密码（密码 ≥ 8 位）后进入；之后访问管理面板需登录（部署的站点公开访问）。账号保存在 `data/auth.json`（Docker 中为卷 `php_data`），重启服务不丢失。

### 数据持久化说明（重要）
- 上传/编辑的文件保存在卷 `php_www` 中，账号和站点配置保存在卷 `php_data`（`/data`）中，**容器重启（`docker restart`）、重建（`docker compose up`）、重拉镜像都不会丢失**。两个卷缺一不可：不挂 `/data`，重建容器后账号和站点配置会丢。
- 只有显式删除卷才会清空数据：
  ```bash
  docker compose down -v      # 删除容器并删除卷（数据清空）
  # 或仅删卷：
  docker volume rm php_www
  ```
- 首次启动卷为空时，容器会自动把内置默认站点（含 `index.html`）复制进卷；之后以卷内文件为准。

---

## 本地运行（Windows）

1. 安装 PHP（需含 `php-cgi.exe`），例如 `C:\php-8.3.31-nts-Win32-vs16-x64`
2. 创建虚拟环境并安装依赖：
   ```bat
   python -m venv .venv
   .venv\Scripts\pip install -r requirements.txt
   ```
3. 启动（指定 php-cgi 路径，默认会自动探测常见位置）：
   ```bat
   set PHP_CGI=C:\php-8.3.31-nts-Win32-vs16-x64\php-cgi.exe
   .venv\Scripts\python.exe app.py
   ```
   或直接双击 `start_server.bat`。

---

## 构建并推送到 Docker Hub

镜像名：`ken01982/php-server`

### 方式一：GitHub Actions 自动构建（推荐）

把本仓库推送到 GitHub（`ldpc520/php-server`）后，每次 push 到 `main`/`master` 会自动构建并推送到 Docker Hub。

在 GitHub 仓库 **Settings → Secrets and variables → Actions → New repository secret** 中添加：

| Name | Value |
|------|-------|
| `DOCKERHUB_USERNAME` | `ken01982` |
| `DOCKERHUB_TOKEN` | 你的 Docker Hub **访问令牌**（Account Settings → Security → Access Tokens，不要用密码） |

> 推送标签 `v1.0.0` 时还会生成对应版本标签镜像；默认分支推送生成 `latest`。

### 方式二：本地手动构建推送

```bat
# Windows：先 docker login，再
build.bat

# Linux / macOS：
chmod +x build.sh
./build.sh
```

---
### 方式三：以ComPose构建，以飞牛为例
```
version: "3.8"

services:
  php-server:
    image: ken01982/php-server:latest
    container_name: php-server
    ports:
      - "5000:5000"
      # 多站点端口段：添加站点时端口选 15001-15050 之间
      - "15001-15050:15001-15050"
    volumes:
      - /vol1/1000/docker/php-server/www:/www
      # 账号和站点配置必须挂这个卷，不然重建容器就丢
      - /vol1/1000/docker/php-server/data:/data
    restart: unless-stopped
```


---
## 环境变量

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `PHP_CGI` | 自动探测 | php-cgi 可执行文件路径 |
| `PHP_SERVER_DOCROOT` | `./www` | 文档根目录 |
| `PHP_SERVER_HOST` | `0.0.0.0` | 监听地址 |
| `PHP_SERVER_PORT` | `5000` | 监听端口 |
| `AUTH_DIR` | `./data`（Docker 镜像内为 `/data`） | 账号与站点配置目录（`auth.json` / `secret.key` / `sites.json`）；Docker 部署必须把 `/data` 挂卷持久化 |

---

## 说明

- 站点文件放进各站点自己的目录（在「文件」里能看到，目录名形如 `192.168.1.100_8081`），通过站点端口对外访问。
- 根目录默认优先显示 `index.html`（宝塔风格默认页）；若存在 `index.php` 仍可通过 `/index.php` 访问，部署 PHP 站点时建议把入口命名为 `index.php`。
- Docker 镜像基于 `python:3.11-slim`，通过 Sury 源安装多版本 `php-cgi`：默认 PHP 8.4，另含 PHP 7.4，可在站点列表里切换；兼容 PHP 7.0+ 写法。

---

## 更新日志

### v1.7.1（安全修复）
- 敏感文件拦截补全：`.ini .conf .sql .zip .tar .gz .tgz .log .bak .old .inc` 及 `data/` 目录整体禁止公开访问（`.json` 只拦 `data/` 下，不误伤前端数据）。
- 登录防爆破：同 IP 连续失败 5 次锁定 10 分钟；新建账号密码下限提升到 8 位（现有账号不受影响）。
- 分享直链的 HTML 增加 `Content-Security-Policy: sandbox` 隔离头。
- PHP 执行环境变量改为白名单透传，不再暴露容器全部环境变量。
- 会话 Cookie 显式 `HttpOnly` + `SameSite=Lax`，有效期 7 天。
- README 同步仓库地址、PHP 版本与已有功能说明。
