```
vi /usr/lib/systemd/system/php-fpm.service
```

```
[Unit]
Description=php-fpm
After=network.target
[Service]
Type=forking
ExecStart="/usr/local/php/sbin/php-fpm"
PrivateTmp=true
[Install]
WantedBy=multi-user.target
```