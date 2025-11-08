**删除整个系统中的php文件**
```sh
find / -name *.php | xargs rm -rf
```
**停止阿里云助手服务**
```sh
systemctl stop aliyun.service
```
**删除整个系统中的关于阿里云的文件，并且忽略文件大小写**
```sh
find / -iname aliyun* | xargs rm -rf
```
**阿里云ECS服务器，请在服务器上以root权限执行以下命令**
```sh
wget "http://update2.aegis.aliyun.com/download/uninstall.sh" && chmod +x uninstall.sh && ./uninstall.sh
```
**非阿里云服务器，请在服务器上以root权限执行以下命令**
```sh
wget "http://update.aegis.aliyun.com/download/uninstall.sh" && chmod +x uninstall.sh && ./uninstall.sh
```