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
### 配置文件内容为
```code
{
  "inbounds": [
    {
      "port": 10000, // 修改端口
      "listen": "127.0.0.1",
      "protocol": "vless",
      "settings": {
        "decryption": "none",
        "clients": [
          {
            "id": "76264082-4d96-4024-83d1-0aaa64d635e6", // uuid 自行修改
            "level": 9,
            "alterId": 19
          }
        ]
      },
      "streamSettings": {
        "network": "ws",
        "wsSettings": {
          "path": "/ray", // 代理服务器的路径，自行修改
          "host": "baidu.com" // 当前代理服务器的域名，自行修改
        }
      }
    }
  ],
  "outbounds": [
    {
      "protocol": "freedom",
      "settings": {}
    }
  ]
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
location /ray { 
        # ================= 主动防御拦截逻辑 =================
        # 默认判定为非法请求 (0)
        set $is_valid 0;

        # 1. 如果是合法的 WebSocket 请求，放行 (标记为 1)
        if ($http_upgrade = "websocket") {
            set $is_valid 1;
        }

        # 2. 如果是合法的 xHTTP 请求 (检查自定义暗号)，放行 (标记为 1)
        # 这里的 x-my-secret 和 123456 请自行替换成更复杂的字母数字组合
        if ($http_x_my_secret = "123456") {
            set $is_valid 1;
        }

        # 3. 如果既不是 WSS，也没有正确的 xHTTP 暗号，直接重定向到首页
        if ($is_valid = 0) {
            rewrite ^(.*)$ https://$host;
        }
        # ====================================================

        # 指向你的 Xray 后端端口
        proxy_pass http://127.0.0.1:10080; 
        
        # ---------------- 通用反代标准配置 ----------------
        proxy_redirect off;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        # ---------------- WebSocket 兼容层 ----------------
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
