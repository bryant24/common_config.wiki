```
wget http://download.redis.io/releases/redis-3.2.8.tar.gz
tar zxvf redis-3.2.8.tar.gz
cd redis-3.2.8
yum install gcc make
make MALLOC=libc
make install
cd utils/
./install_server.sh

```
