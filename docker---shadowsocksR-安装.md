centos 7
```
sudo yum -y install docker-io
```

```
service docker start
```

```
docker pull jerrycao/shadowsocksr-docker
```

假设密码是`9MLSpPmNt`，tcp端口是1111，udp端口是1111
```
docker run -d -p 1111:8388/tcp -p 1111:8388/udp smounives/shadowsocksr-docker -s 0.0.0.0 -p 8388 -k 9MLSpPmNt -m none -o tls1.2_ticket_auth -O auth_chain_a
```

最后看下防火墙是否开放了1111端口的tcp、udp
```
firewall-cmd --list-ports
```

