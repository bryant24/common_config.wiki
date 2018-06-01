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
