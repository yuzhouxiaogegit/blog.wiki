**查找出xxx目下的css文件并且复制到xxx目录中 **

```linux
find /www/ -iname "*.css" | xargs -i cp {} /www/static_file
```


**匹配所有js和css文件重写到指定目录且只保留文件名**

```nginx
location ~ .*\.(js|css)$ {
    expires 30d; # 缓存30天
    # 重写到指定目录 break是不在发生新的请求
    rewrite ^/.*/(.*)$ /wp-content/cache/static_file/$1 break;
}
```