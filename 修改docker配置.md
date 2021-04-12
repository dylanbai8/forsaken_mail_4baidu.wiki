
## 查看容器ID
```
docker ps -a
```

## 导出配置文件
```
docker cp 容器名:/forsaken-mail/config-default.json /root
```

## 修改配置
```
/root/config-default.json
```

## 导入配置文件
```
docker cp /root/config-default.json 容器名:/forsaken-mail
```
重启docker使配置生效。

## 域名解析 xx@vip.qq.com
```
MX记录
vip.qq.com mx 10 mx.vip.qq.com

A记录
mx.vip.qq.com 8.8.8.8

```


