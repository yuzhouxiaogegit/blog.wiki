**nginx常用的静态文件缓存设置**
```nginx
location ~ .*\.(js|css|eot|ttf|woff|woff2|otf|ico|svg|gif|jpg|jpeg|png|bmp|swf|webp|mp4|flv|txt|bmp|doc|zip|docx|rar)$ {
    expires 30d; # 缓存30天
    error_log /dev/null;
    access_log off;
}
````