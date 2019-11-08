#### 安装wget，digitalocean默认没有安装wget，安装一下
```
yum -y install wget
```

#### 执行BBR PLUS修正版一键脚本
```
wget -N --no-check-certificate "https://raw.githubusercontent.com/chiakge/Linux-NetSpeed/master/tcp.sh" && chmod +x tcp.sh && ./tcp.sh
```

2 重启
7 运行