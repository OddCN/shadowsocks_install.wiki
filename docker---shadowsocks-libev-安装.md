centos 7
```
yum -y install docker-io
```

```
service docker start
```

```
docker pull shadowsocks/shadowsocks-libev
```

假设密码是`9MLSpPmNt`，tcp端口是1111，udp端口是1111
```
docker run -e PASSWORD=9MLSpPmNt -p1111:8388 -p1111:8388/udp -d --name ss --restart always --fast-open -m aes-256-cfb shadowsocks/shadowsocks-libev
```

最后看下防火墙是否开放了1111端口的tcp、udp
```
firewall-cmd --list-ports
```

如果端口未开启，开启1111端口，并重启防火墙

```
firewall-cmd --zone=public --add-port=1111/tcp --add-port=1111/udp --permanent
```

```
firewall-cmd --reload
```
