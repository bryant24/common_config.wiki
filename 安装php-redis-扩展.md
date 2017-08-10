`wget https://github.com/nicolasff/phpredis/archive/master.zip`
`unzip master.zip `
`cd phpredis-master`
`/data/apps/php5.5.0/bin/phpize ` 
注：此处phpize的路径，用户需要以自己环境的路径为准
`./configure —with-php-config=/data/apps/php5.5.0/bin/php-config`
注：此处php-config的路径，用户需要以自己环境的路径为准
`make`
`make install`


php.ini
extension = redis.so