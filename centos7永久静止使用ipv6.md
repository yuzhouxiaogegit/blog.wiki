修改配置文件
```sh
vi /etc/sysctl.conf
```
追加到sysctl.conf文件后面
```sh
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1
net.ipv6.conf.lo.disable_ipv6 = 1
```
修改配置生效：
```sh
sysctl -p
```
重启网卡：
```sh
service network restart
```
