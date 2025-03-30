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