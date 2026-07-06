**xray 安装教程**

# 一键安装脚本（xray + ws）手写脚本
```code
wget https://raw.githubusercontent.com/yuzhouxiaogegit/blog/main/file/xray_ws_install.sh && bash xray_ws_install.sh
```
# 一键安装脚本（xray + xhttp + reality）手写脚本
```code
(curl -sLo xray.sh https://raw.githubusercontent.com/yuzhouxiaogegit/blog/main/file/xhttp.sh || wget -qO xray.sh https://raw.githubusercontent.com/yuzhouxiaogegit/blog/main/file/xhttp.sh) && bash xray.sh
```
# bbr 加速脚本
```code
bash <(curl -Lso- https://git.io/kernel.sh)
```
# gost 一键安装脚本
```code
wget --no-check-certificate -O gost.sh https://raw.githubusercontent.com/KANIKIG/Multi-EasyGost/master/gost.sh && chmod +x gost.sh && ./gost.sh
```

# macos 客户端软件
[macos 客户端软件下载地址](https://github.com/2dust/v2rayN/releases)

### v2rayN Mac版打开时如果提示“v2rayN已损坏，无法打开”，请在终端窗口运行以下命令
```code
xattr -cr /Applications/v2rayN.app
```


### 一键安装脚本（xray）官方脚本
```code
bash -c "$(curl -L https://github.com/XTLS/Xray-install/raw/main/install-release.sh)" @ install
```
### 修改配置文件 config.json
```code
cd /usr/local/etc/xray
```
### xray 基础配置信息
```code
{
  "log": {
    "loglevel": "warning"
  },
  "dns": {
    "servers": [
      "8.8.8.8",
      "8.8.4.4",
      "1.1.1.1",
      "1.0.0.1",
      "208.67.222.222",
      "localhost"
    ]
  },
  "stats": {},
  "api": {
    "tag": "api",
    "services": [
      "StatsService"
    ]
  },
  "policy": {
    "levels": {
      "0": {
        "statsUserUplink": true,
        "statsUserDownlink": true
      }
    },
    "system": {
      "statsInboundUplink": true,
      "statsInboundDownlink": true,
      "statsOutboundUplink": true,
      "statsOutboundDownlink": true
    }
  },
  "inbounds": [
    {
      "tag": "proxy",
      "listen": "{{ PROXY_LISTEN }}",
      "port": {{ PROXY_PORT }},
      "protocol": "{{ PROXY_PROTOCOL }}",
      "settings": {{ PROXY_SETTINGS }},
      "streamSettings": {{ PROXY_STREAM_SETTINGS }},
      "sniffing": {
        "enabled": true,
        "destOverride": [
          "http",
          "tls",
          "quic"
        ]
      }
    },
    {
      "listen": "127.0.0.1",
      "port": 10085,
      "protocol": "dokodemo-door",
      "settings": {
        "address": "127.0.0.1"
      },
      "tag": "api"
    }
  ],
  "outbounds": [
    {
      "tag": "direct",
      "protocol": "freedom",
      "settings": {}
    },
    {
      "tag": "blocked",
      "protocol": "blackhole",
      "settings": {}
    },
    {
      "tag": "api",
      "protocol": "blackhole",
      "settings": {}
    }
  ],
  "routing": {
    "domainStrategy": "AsIs",
    "rules": [
      {
        "type": "field",
        "outboundTag": "blocked",
        "domain": [
          "geosite:category-ads-all",
          "geosite:category-metrics",
          "geosite:malware",
          "geosite:phishing",
          "geosite:cryptominer"
        ]
      },
      {
        "type": "field",
        "inboundTag": [
          "api"
        ],
        "outboundTag": "api"
      }
    ]
  }
}
```
### 也可直接下载配置文件内容 config.json 到/usr/local/etc/xray目录下进行修改
```code
wget https://raw.githubusercontent.com/yuzhouxiaogegit/blog/main/file/config.json
```
### 设置开机启动
``` code
sudo systemctl enable xray
```
### 关闭开机启动
``` code
sudo systemctl disable xray
```
### 重启xray服务
``` code
sudo systemctl restart xray
```
### 查看是否开启状态
``` code
sudo systemctl status xray
```
### 启动
``` code
sudo systemctl start xray
```
### 停止
``` code
sudo systemctl stop xray
```

### 配置nginx 转发

```code
    location /UWieTTcz { 
        # 指向你的 Xray 后端端口
        proxy_pass http://127.0.0.1:20442; 
        
        # ---------------- 通用反代标准配置 ----------------
        proxy_redirect off;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        # ---------------- WebSocket 兼容层 ----------------
        # 即使是 XHTTP，保留这部分也无妨，Nginx 会根据客户端请求自动处理
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        # ---------------- xHTTP 核心优化层 ----------------
        proxy_buffering off;
        proxy_request_buffering off;
        chunked_transfer_encoding on;
        
        # ---------------- 长连接保活层 ----------------
        proxy_connect_timeout 60s;
        proxy_send_timeout 3600s;
        proxy_read_timeout 3600s;
    }

```


### 配置定时任务，每周自动更新 xray

```code
 crontab -e
```
### 每周六，23点定时更新并且重启
```code
0 23 * * 6  bash -c "$(curl -L https://github.com/XTLS/Xray-install/raw/main/install-release.sh)" @ install && systemctl restart xray
```
### 重载定时任务配置
```code
systemctl reload crond.service
```
### 重启定时任务
```code
systemctl restart crond.service
```
