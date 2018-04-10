centos 7
```
sudo yum -y install docker-io
```

```
service docker start
```

```
docker pull shadowsocks/shadowsocks-libev
```

假设密码是`9MLSpPmNt`，tcp端口是1111，udp端口是1111
```
docker run -e PASSWORD=9MLSpPmNt -p1111:8388 -p1111:8388/udp -d --restart always shadowsocks/shadowsocks-libev
```

