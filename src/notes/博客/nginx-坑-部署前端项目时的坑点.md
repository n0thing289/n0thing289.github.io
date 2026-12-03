# nginx-坑-部署前端项目时的坑点

## location 的尾部要不要/ ？

```
nginx.conf

location /api{
	...
}

location /api/{
	...
}
```

对于前缀匹配来说，/api 和 /api/ 是一样的效果，有没有都可以

## proxy_pass 的尾部要不要/ ？



1. 配置 **proxy_pass** 时，当在后面的 **url** 加上了 **/**，相当于是绝对路径，则 **Nginx** 不会把 **location** 中匹配的路径部分加入代理 **uri**。

```
nginx.conf
location /api {
	proxy_pass https://target/;
}
```

比如，我们访问 **http://localhost/api/test.html**，最终代理到 **URL** 是 **http://target/test.html**



2. 如果配置 **proxy_pass** 时，后面没有 **/**，**Nginx** 则会把匹配的路径部分加入代理 **uri**。

   ```
   nginx.conf
   location /api {
   	proxy_pass https://target;
   }
   ```

   比如，我们访问 **http://localhost/api/test.html**，最终代理到 **URL** 是 **http://target/api/test.html**

