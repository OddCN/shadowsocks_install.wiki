centos 7
```
sudo yum -y install docker-io
```

```
service docker start
```

```
docker pull jpacg/shadowsocksr
```

假设密码是`9MLSpPmNt`，tcp端口是1111，udp端口是1111
```
docker run -d --name ssr -p 1111:8388/tcp -p 1111:8388/udp jpacg/shadowsocksr -s 0.0.0.0 -p 8388 -k 9MLSpPmNt -m none -o tls1.2_ticket_auth -O auth_chain_a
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

**以下内容可忽略**

More Options

```
usage: ssserver [OPTION]...
A fast tunnel proxy that helps you bypass firewalls.

You can supply configurations via either config file or command line arguments.

Proxy options:
  -c CONFIG              path to config file
  -s SERVER_ADDR         server address, default: 0.0.0.0
  -p SERVER_PORT         server port, default: 8388
  -k PASSWORD            password
  -m METHOD              encryption method, default: aes-256-cfb
  -O PROTOCOL            protocol plugin, default: verify_simple
  -o OBFS                obfsplugin, default: http_simple
  -t TIMEOUT             timeout in seconds, default: 300
  --fast-open            use TCP_FASTOPEN, requires Linux 3.7+
  --workers WORKERS      number of workers, available on Unix/Linux
  --forbidden-ip IPLIST  comma seperated IP list forbidden to connect
  --manager-address ADDR optional server manager UDP address, see wiki

General options:
  -h, --help             show this help message and exit
  -d start/stop/restart  daemon mode
  --pid-file PID_FILE    pid file for daemon mode
  --log-file LOG_FILE    log file for daemon mode
  --user USER            username to run as
  -v, -vv                verbose mode
  -q, -qq                quiet mode, only show warnings/errors
  --version              show version information
```