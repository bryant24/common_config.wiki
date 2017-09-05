```
wget https://github.com/nicolasff/phpredis/archive/master.zip
unzip master.zip 
cd phpredis-master
/usr/local/php/bin/phpize
``` 
注：此处phpize的路径，用户需要以自己环境的路径为准
```
./configure --with-php-config=/usr/local/php/bin/php-config
make
make install
```


php.ini
```
extension = redis.so
```