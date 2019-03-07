# 安装shadowsocks

centos

```
yum -y install docker-io
service docker start
docker run -dt --name ss -p <your_port>:6443 mritd/shadowsocks -s "-s 0.0.0.0 -p 6443 -m aes-256-cfb -k test123"
```

```
开发端口 或 修改云主机防火墙规则
```