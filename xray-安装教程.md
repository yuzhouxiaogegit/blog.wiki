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
        # ================= 协议嗅探拦截 (已注释) =================
        # 说明：如果你只跑纯 WebSocket，可以取消下面三行的注释来防止主动探测。
        # 警告：如果你要跑 xHTTP (SplitHTTP)，绝对不能取消注释，否则 xHTTP 流量会被重定向到首页！
        # if ($http_upgrade != "websocket") { 
        #     rewrite ^(.*)$ https://$host;
        # }

        # 指向你的 Xray 后端端口 (注意修改为你实际的端口)
        proxy_pass http://127.0.0.1:10080; 
        
        # ---------------- 通用反代标准配置 ----------------
        proxy_redirect off;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        # ---------------- WebSocket 兼容层 ----------------
        # 即使是 xHTTP 流量，带上这两行也不会报错，Nginx 会自动透传
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        # ---------------- xHTTP 核心优化层 (兼顾提速 WS) ----------------
        # 彻底关闭缓冲，实现极低延迟的流式传输 (xHTTP 刚需)
        proxy_buffering off;
        proxy_request_buffering off;
        
        # 开启分块传输 (xHTTP 刚需)
        chunked_transfer_encoding on;
        
        # ---------------- 长连接保活层 ----------------
        # 维持 1 小时不断线，防止看视频或 SSH 挂机时被 Nginx 掐断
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
