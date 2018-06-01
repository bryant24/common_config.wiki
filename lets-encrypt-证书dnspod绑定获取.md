1. 更新
```
yum update && yum install curl -y && yum install cron -y && yum install socat -y
```
2. 获取acme
```
curl https://get.acme.sh | sh
```

3. 设置dnspod api token
```
export DP_Id="ID数字"
export DP_Key="Token字符串"
```

4. 签发证书
```
 ~/.acme.sh/acme.sh --issue -d yourdomain.com -d *.yourdomain.com --dns dns_dp
```

5. 自动续约后要进行reload nginx

6. nginx 配置
```
server
    {
        listen 443 ssl;

        ssl on;
        ssl_certificate /root/.acme.sh/abc.com/fullchain.cer;
        ssl_certificate_key /root/.acme.sh/abc.com/abc.com.key;

        ssl_session_cache  builtin:1000  shared:SSL:10m;
        ssl_protocols  TLSv1 TLSv1.1 TLSv1.2;
        ssl_ciphers ECDHE-RSA-AES128-GCM-SHA256:ECDHE:ECDH:AES:HIGH:!NULL:!aNULL:!MD5:!ADH:!RC4:!DH:!DHE;
        ssl_prefer_server_ciphers on;

        ...
    }
```
