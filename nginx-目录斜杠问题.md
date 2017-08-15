增加如下即可
```
location / {
        index index.html index.php;
        if (-d $request_filename){
                rewrite ^(.*)([^/])$ http://$http_host/$1$2/ permanent;
        }
}
```