---
title: "使用 Nginx 反代 qBittorrent 的 WebUI"
summary: "用 Nginx 反代 qBittorrent 的 WebUI ，配上 TLS 和 HTTP Basic Authrntication"
date: "2026-10-30"
---

有时候我会在我的香橙派上用 aria2 下载东西，它对 HTTP(S) 的支持还算不错，但是它似乎对 magnet 不太友好。

在同一局域网里，我电脑上的 qBittorrent 能很快获取到 torrent 的元数据，而 aria2 死活获取不到元数据。如果是下载 Debian 镜像这种热度很高的文件，问题倒是不大，但对于一些小众资源来说，aria2 几乎完全不可用。

所以，我就给它安装了 qBittorrent ，使用 WebUI 远程管理。

```shell
sudo apt update
sudo apt install qbittorrent-nox

qbittorrent-nox --webui-port=30000
# 需要按 Enter 以确认它的 Legal notice ，然后它会打印默认的用户名和临时密码
```

如果在局域网里使用这个面板，没啥问题，如果在外网访问这个面板，这不够安全。

所以，接下来就是设置 Nginx 反代。

```shell
sudo apt install nginx

# 防火墙规则
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

先获取一个 TLS 证书。安装 acme.sh ：

```shell
curl https://get.acme.sh | sh -s email=my@example.com
```

写一个脚本调用它：

```shell
# acme.sh 安装时会在 .bashrc 里设置脚本里用不了的 alias ，这里需要设置 PATH
export PATH=$PATH:~/.acme.sh

# 因为以 root 身份调用 acme.sh 会报错，所以临时把它设为全部用户可写
sudo chmod o+w -R /var/www/

acme.sh --issue --server letsencrypt -d example.com -w /var/www/html
acme.sh --install-cert -d example.com \
    --fullchain-file /var/www/cert/fullchain.pem \
    --key-file /var/www/cert/key.pem
    
sudo chmod o-w -R /var/www/

sudo systemctl force-reload nginx
```

然后按照 qBittorrent 的这个 wiki ：[NGINX Reverse Proxy for Web UI](https://github.com/qbittorrent/qBittorrent/wiki/NGINX-Reverse-Proxy-for-Web-UI) ，修改默认的`/etc/nginx/sites-available/default`：

```text
server {
    listen 80 default_server;
    listen [::]:80 default_server;

    listen 443 ssl default_server;
    listen [::]:443 ssl default_server;
    ssl_certificate /var/www/cert/fullchain.pem;
    ssl_certificate_key /var/www/cert/key.pem;

    root /var/www/html;

    index index.html index.htm index.nginx-debian.html;

    server_name _;

    location / {
        proxy_pass         http://127.0.0.1:30000/;
        proxy_http_version 1.1;

        proxy_set_header   Host               $proxy_host;
        proxy_set_header   X-Forwarded-For    $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Host   $http_host;
        proxy_set_header   X-Forwarded-Proto  $scheme;
    }

    location / {
        try_files $uri $uri/ =404;
    }
}
```

重新加载配置：

```shell
sudo systemctl force-reload nginx
```

中国移动没有封锁公网的 80/443 访问，至少 IPv6 是这样。

在浏览器里访问面板，它的 logo 和 CSS 都加载不出来，也登录不了。WebUI 获取 CSS 时会访问`/css`，而不是`./css`，Nginx 就会把它路由到`/var/www/html`，就会 404 。

之前我一直以为 qBittorrent 的 WebUI 是 Qt Web 之类的跨平台 UI 框架，现在打开 DevTools 看了才知道是用原生的 DOM 。

没办法，只能把 WebUI 放到`/`，但如果这样的话，别人访问网站，一眼就知道我这里部署了 qBittorrent ，万一 qBittorrent 出了什么安全漏洞，很容易让我的香橙派被攻击。

所以用 Nginx 加一层认证。

```shell
sudo apt install apache2-utils
sudo htpasswd -c /etc/nginx/.htpasswd admin
```

然后输入密码。

修改 Nginx 的配置文件：

```text
server {
    # ...

    location / {
        auth_basic           "Admin panel";
        auth_basic_user_file /etc/nginx/.htpasswd;

        proxy_pass         http://127.0.0.1:30000/;
        proxy_http_version 1.1;

        # ...
    }
}
```

为了能继续用 acme.sh 获取到 TLS 证书，在 80 端口留一个 server 。创建`/etc/nginx/sites-enabled/default80.conf`：

```text
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    
    root /var/www/html;
    index index.html index.htm index.nginx-debian.html;
    server_name _;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

登进 qBittorrent 的 WebUI 之后修改默认密码，完成。