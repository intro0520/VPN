# 🛰️ 自建机场完整教程（3X-UI + 3xui-hub）

> 面向商业化部署的完整中文教程，涵盖服务器端 + 用户订阅端的全流程部署步骤。

---

## 📋 项目简介

### 服务端：3X-UI

3X-UI 是一个先进的开源 Web 控制面板，用于管理 [Xray-core](https://github.com/XTLS/Xray-core) 服务器。提供简洁、多语言的界面，用于部署、配置和监控各种代理与 VPN 协议——从单台 VPS 到多节点部署。

作为原始 X-UI 项目的增强分支（fork），增加了更广泛的协议支持、更好的稳定性、按客户端的流量统计以及许多提升使用体验的功能。

**核心能力：**
- 多协议入站：VLESS、VMess、Trojan、Shadowsocks、WireGuard、Hysteria2、HTTP、SOCKS
- 现代传输：TCP、mKCP、WebSocket、gRPC、HTTPUpgrade、XHTTP（XTLS、TLS、REALITY 加密）
- 按客户端管理：流量配额、到期日期、IP 限制、实时在线状态
- 流量统计：按入站、按客户端、按出站统计
- 内置订阅服务器，支持多种输出格式和自定义页面模板
- Telegram 机器人远程监控
- RESTful API + Swagger 文档

### 用户订阅端：3xui-hub（ControlHub）

**3xui-hub (ControlHub)** 是一个专为 3x-ui 设计的用户订阅管理中枢平台，提供完整的用户注册、套餐购买、订阅获取、流量统计、工单反馈等前台功能，以及用户管理、节点管理、套餐管理、订单管理、公告系统、邮件配置、数据库备份等后台功能。

---

## 🖥️ 第一部分：3X-UI 服务端部署

### 前置条件

| 资源 | 最低要求 |
|------|----------|
| 内存 | 512MB+（推荐 1GB+） |
| 操作系统 | Ubuntu 20.04+ / Debian 11+ / CentOS 8+ |
| 网络 | 海外服务器（国内需备案） |
| 域名 | 用于申请 SSL 证书（可选但不推荐省略） |

### 步骤 1：更新系统

```bash
# Debian/Ubuntu
apt update -y && apt upgrade -y
apt install -y curl wget socat
```

```bash
# CentOS
yum update -y
yum install -y curl wget socat
```

### 步骤 2：一键安装 3X-UI

```bash
bash <(curl -Ls https://raw.githubusercontent.com/MHSanaei/3x-ui/master/install.sh)
```

安装过程会提示：
1. 输入管理员用户名（默认随机）
2. 输入管理员密码（默认随机）
3. 设置 Web 面板监听端口（默认 2053）
4. 选择 Xray-core 版本（推荐最新版）

安装完成后，终端会显示：
- 管理员账号 / 密码
- 面板访问地址：`http://IP:端口`

### 步骤 3：管理面板（初始化配置）

输入 `x-ui` 调出内置管理脚本：

```bash
x-ui
```

选择对应编号操作：
- **【1】**：查看面板状态
- **【2】**：设置面板管理员账号
- **【3】**：设置面板管理员密码
- **【4】**：设置监听端口
- **【5】**：设置面板访问路径（推荐自定义随机路径提升安全性）
- **【6】**：查看当前凭据
- **【7】**：设置 SSL 证书（需要域名）
- **【8】**：重置 SSL 证书
- **【14】**：设置 TG 机器人
- **【16】**：显示当前配置
- **【17】**：放行端口（重要！必须执行）
- **【19】**：启动订阅转换（Clash/Surge 等格式转换）
- **【22】**：TCP Fast Open
- **【24】**：端口检测

### 步骤 4：放行防火墙端口

新安装后端口默认关闭，**必须先放行面板端口和入站端口**：

```bash
x-ui
# 选择【22】按提示输入需要放行的端口
# 面板端口 + 后续创建的入站端口都需要放行
```

### 步骤 5：开启 HTTPS（强烈推荐）

#### 5.1 准备域名
将域名 A 记录解析到服务器 IP，**关闭 CDN 代理**（云朵变灰），否则证书申请失败。

#### 5.2 申请 SSL 证书

```bash
x-ui
# 选择【7】→【1】申请证书
# 提示输入域名
```

脚本使用 ACME 自动申请和续签 Let's Encrypt 证书，证书路径类似：
```
/root/.acme.sh/yourdomain.com_ecc/fullchain.cer
/root/.acme.sh/yourdomain.com_ecc/yourdomain.com.key
```

#### 5.3 配置面板 HTTPS
在 Web 面板中：
1. 左侧菜单 → **面板设置 → 常规**
2. 填写证书公钥路径 + 私钥路径
3. 点击 **保存** → **重启面板**

后续访问使用 `https://域名:端口/访问路径`

### 步骤 6：配置 Telegram 机器人（强烈推荐）

提供远程监控、每日备份、流量告警、到期通知等功能。

#### 6.1 创建 Bot
Telegram 找 [@BotFather](https://t.me/BotFather) → `/newbot` → 设置名称和用户名（以 bot 结尾）→ 获得 Token

#### 6.2 获取管理 Chat ID
Telegram 找 [@userinfobot](https://t.me/userid_bot) 发送任意消息 → 获得 ID

#### 6.3 面板配置
Web 面板：**面板设置 → 机器人配置**
| 参数 | 值 |
|------|------|
| TG Token | BotFather 提供的 Token |
| 管理员 Chat ID | 用户 ID |
| 定时通知 | `0 */6 * * * *`（每6小时） |
| 过期通知 | 启用 |
| 流量上限 | 启用 + 设置阈值 |
| 数据库备份 | 启用 |
| CPU 负载 | 启用 |

### 步骤 7：创建入站（节点实例）

左侧菜单 → **入站列表 → 添加入站**

推荐配置（VLESS + XTLS Reality Vision）：

| 参数 | 推荐值 |
|------|------|
| 协议 | VLESS |
| 监听端口 | 443（或高位端口如 40000-65000） |
| 传输 | TCP（Raw） |
| 安全 | Reality |
| SNI | 目标网站（如 `www.microsoft.com`、`www.apple.com`） |
| 目标（Dest） | SNI + `:443` |
| 流控 | `xtls-rprx-vision-udp443` |
| PROXY Protocol | 如有 CDN 中转则开启 |
| 备用（Fallback） | 默认 |

#### 7.1 添加客户端（在创建的入站下操作）
点击入站列表**添加入站** → 点击右侧**添加客户端** → 设置：
- 邮箱（用于识别和 API 搜索）
- 流量限制（如 100GB）
- 到期时间（如 30 天后）
- IP 限制（可选）

#### 7.2 获取订阅分享
点击客户端行的 **分享按钮**：
- **分享链接**：完整 URI 可直接导入客户端
- **二维码**：Shadowrocket/v2rayNG 扫码导入
- **订阅地址**：`http://IP:端口/sub/{UUID}`（支持所有兼容客户端）

---

## 🔌 第二部分：3xui-hub 用户订阅端部署

### 技术栈

| 层级 | 技术 |
|------|------|
| 后端 | Laravel 13 + PHP 8.3+ + MySQL |
| 前端 | Vue 3.5 + Vite 8 + Pinia 3 + Tailwind CSS 3 |
| 动画 | GSAP 3 |
| 认证 | Session（管理员）+ Bearer Token（用户） |
| 支付 | MD5 签名对接第三方支付网关 |
| 2FA | Google Authenticator (TOTP) |

### 前置条件

| 软件 | 版本要求 |
|------|------|
| PHP | 8.3+ |
| MySQL | 8.0+ |
| Composer | 2.x+ |
| Node.js | 18+ |
| Nginx/Apache | 任意 |
| 海外 VPS | 推荐（需支持验证码邮件发送） |

### 方式一：Docker 一键部署（推荐）

```bash
git clone https://github.com/YouzSpace/3xui-hub.git
cd 3xui-hub/docker
docker compose up -d
```

访问 **http://服务器IP:8080** 进入初始化设置。

常用命令：
```bash
docker compose logs -f      # 查看日志
docker compose up -d --build # 更新并重启
docker compose restart       # 重启
docker compose down          # 停止
```

### 方式二：手动部署

#### 2.1 安装依赖（Debian/Ubuntu）
```bash
# PHP 及扩展
apt install -y php8.3 php8.3-fpm php8.3-cli php8.3-mysql \
  php8.3-bcmath php8.3-xml php8.3-mbstring php8.3-curl php8.3-zip

# MySQL
apt install -y mysql-server
mysql -uroot -p
CREATE DATABASE 3xuihub CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER '3xuihub'@'localhost' IDENTIFIED BY '强密码';
GRANT ALL PRIVILEGES ON 3xuihub.* TO '3xuihub'@'localhost';
FLUSH PRIVILEGES;
EXIT;

# Composer
curl -sS https://getcomposer.org/installer | php
mv composer.phar /usr/local/bin/composer
```

#### 2.2 部署代码
```bash
cd /var/www
git clone https://github.com/YouzSpace/3xui-hub.git
cd 3xui-hub

# 后端依赖
composer install --no-dev --optimize-autoloader

# 配置
cp .env.example .env
php artisan key:generate
```

编辑 `.env`：
```env
APP_NAME="Your Site Name"
APP_ENV=production
APP_KEY=（自动生成）
APP_DEBUG=false
APP_URL=https://你的域名

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=3xuihub
DB_USERNAME=3xuihub
DB_PASSWORD=强密码

MAIL_MAILER=smtp
MAIL_HOST=smtp.exmail.qq.com
MAIL_PORT=465
MAIL_USERNAME=no-reply@你的域名
MAIL_PASSWORD=邮箱密码
MAIL_ENCRYPTION=ssl
MAIL_FROM_ADDRESS=no-reply@你的域名
MAIL_FROM_NAME="${APP_NAME}"

# 3x-ui 面板地址（用于同步流量）
XUI_URL=http://3x-ui服务器IP:端口
```

#### 2.3 初始化数据库
```bash
php artisan migrate
php artisan db:seed  # 填充初始管理员账号等基础数据
```

#### 2.4 前端构建
```bash
cd frontend
npm install
npm run build
cp -r dist/* ../public/
```

#### 2.5 Nginx 配置
```nginx
server {
    listen 80;
    server_name 你的域名;
    root /var/www/3xui-hub/public;

    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-Content-Type-Options "nosniff";

    index index.php;

    charset utf-8;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }

    error_page 404 /index.php;

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.3-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

#### 2.6 设置计划任务
```bash
crontab -e
* * * * * cd /var/www/3xui-hub && php artisan schedule:run >> /dev/null 2>&1
* * * * * cd /var/www/3xui-hub && php artisan queue:work --daemon --sleep=3 --tries=3 >> /dev/null 2>&1
```

### 初始管理员访问

访问 `http://你的域名`，默认管理员账号密码在数据库 seed 中设置。如需重置：
```bash
php artisan tinker
$user = App\Models\User::where('is_admin', 1)->first();
$user->password = Hash::make('新密码');
$user->save();
```

---

## 🔗 第三部分：两端集成配置

### 3xui-hub → 3x-ui 互联（流量同步）

在 3xui-hub Web 管理后台 → **面板设置**：

| 参数 | 示例 |
|------|------|
| 3x-ui 面板地址 | `http://IP:2053/admin` |
| 3x-ui 管理员账号 | `admin` |
| 3x-ui 管理员密码 | `密码` |

配置完成后，3xui-hub 会**每 5 分钟**自动拉取 3x-ui 的流量数据。

### 用户注册同步

3xui-hub 用户注册时，可选同步到 3x-ui 创建客户端：
- 3xui-hub 后台 **用户管理** → 编辑用户 → 点击"同步到 3x-ui"
- 用户在 3xui-hub 购买的套餐流量会自动推送到 3x-ui 对应入站

### 自动化规则

| 规则 | 效果 |
|------|------|
| 流量超限 | 自动禁用 3x-ui 对应客户端 |
| 套餐到期 | 自动禁用 + 前端提醒用户续费 |
| 流量同步 | 每 5 分钟批量同步，支持万级用户 |

---

## 🔧 第四部分：功能增强开源项目

### 4.1 自动化管理

| 项目 | URL | 功能 |
|------|-----|------|
| **terraform-provider-3x-ui** | [batonogov/terraform-provider-threexui](https://github.com/batonogov/terraform-provider-threexui) | 使用 Terraform / OpenTofu 通过 IaC 代码管理 3x-ui 的入站、客户端、面板设置和 Xray 配置。适合运维自动化场景，将节点配置纳入版本控制。 |

### 4.2 中文增强面板

| 项目 | URL | 功能 |
|------|-----|------|
| **3x-ui-cn（中文优化版）** | [udisaw/3x-ui-cn](https://github.com/udisaw/3x-ui-cn) | 基于原版全面汉化的分支版本：自定义安装提示中文化、后台 + TG 机器人默认中文、增加端口检测和网络测速、修复二维码显示、自定义导航页面等。 |
| **3X-UI_TOOLS** | [YoungYannick/3X-UI_TOOLS](https://github.com/YoungYannick/3X-UI_TOOLS) | Tampermonkey 浏览器一键增强脚本：一键开关订阅访问、一键添加出站规则、配置路由规则、批量操作面板。 |
| **teaing-liu/3x-ui** | [teaing-liu/3x-ui](https://github.com/teaing-liu/3x-ui) | 另一个 3X-UI 优化版，包含实用汉化修改和额外中文文档。 |

### 4.3 多节点 & 订阅优化

| 项目 | URL | 功能 |
|------|-----|------|
| **SubConverter（内置功能）** | Web 面板 **x-ui → 24** 内置 | 3x-ui 内置板块，可在面板内安装 SubConverter。安装后访问 `http://IP:18080`，可将 VLESS/VMess 协议转换为 Clash、Surge、Quantumult X、SIP008 等格式。 |
| **3X-UI 节点订阅合并** | [gyqblog.top 教程](https://gyqblog.top/posts/tech-extras/3x-ui-optimize/) | 教程：解决 Vision 流控在多客户端下的兼容性问题，节点配置优化建议。 |

### 4.4 第三方面板（对标竞品）

| 项目 | URL | 功能 |
|------|-----|------|
| **Marzban** | [Gozargah/Marzban](https://github.com/Gozargah/Marzban) | Python 实现的完整面板，内置用户管理、多节点、订阅、API，功能最完整；与 3X-UI 并列的头部开源项目，社区活跃，支持 Xray-core。 |
| **Hiddify-Manager** | [hiddify/Hiddify-Manager](https://github.com/hiddify/Hiddify-Manager) | 支持 20+ 协议的面板，含 Reality、Telegram 代理、Warp 等，在隐私规避审查方面极强，但安装较复杂。 |
| **X-UI（原版）** | [vaxilu/x-ui](https://github.com/vaxilu/x-ui) | 3x-ui 的上游原版，功能较 3x-ui 少，维护状态不活跃，建议直接用 3x-ui。 |

### 4.5 商业闭环生态

| 项目 | URL | 功能 |
|------|-----|------|
| **3xui-hub (ControlHub)** | [YouzSpace/3xui-hub](https://github.com/YouzSpace/3xui-hub) | 本项目第一部分讨论的，对接 3x-ui 的用户订阅端，含支付、订单管理、邮件、自动封禁。 |
| **Pay** | 3xui-hub 内置 | 支持 MD5 签名对接第三方支付网关（需自定义适配），实现用户支付→自动开通订阅的完整闭环。 |

---

## 🛡️ 安全注意

| 注意事项 | 说明 |
|----------|------|
| **使用 VLESS+Reality+Vision** | GFW 检测效率最低的协议组合，开箱即用 |
| **高位端口** | 入站端口使用 40000-65000，减少被扫概率 |
| **勿多省同 IP** | 避免多地区用户连接同一节点，防止被关联 |
| **同一节点勿大流量** | 单用户单节点注意流量平滑 |
| **面板路径随机化** | Web 面板使用非默认路径 |
| **开启 HTTPS** | 保护登录凭据不被中间人窃听 |
| **Fail2ban** | Docker 部署时确认 NET_ADMIN 权限已开启 |
| **定期备份** | 通过 TG 机器人定时备份数据库到本地 |

---

## 🎯 总结

```
用户 ──→ 3xui-hub（前端网站：注册、购买、订阅）──→ 3x-ui（后端服务器：节点管理、流量代理）
                     │
                     └─→ 支付网关（可选）
```

| 步骤 | 操作 |
|------|------|
| 1 | 准备海外 VPS + 域名 |
| 2 | 部署 3x-ui 服务端 |
| 3 | 申请 SSL 证书，启用 HTTPS |
| 4 | 创建入站 + 客户端 |
| 5 | 配置 TG 机器人 |
| 6 | 单独使用 → 完毕 |
| 7 | 需要用户端 → 部署 3xui-hub |
| 8 | 3xui-hub 后台配置 3x-ui 连接信息 |
| 9 | 测试注册、购买、订阅同步是否正常 |

---

> 文档时间：2026-07-03
> 3x-ui 版本：v3.x（最新稳定版）
> 3xui-hub 版本：v1.2.1
