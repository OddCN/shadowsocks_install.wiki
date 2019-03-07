
```
mkdir ~/socat-log

export LISTEN_PORT=
export SS_ADDR=
export SS_PORT=
export LOG_NAME=
nohup socat TCP4-LISTEN:$LISTEN_PORT,reuseaddr,fork TCP4:$SS_ADDR:$SS_PORT >> ~/socat-log/$LOG_NAME-tcp.log 2>&1 &
nohup socat UDP4-LISTEN:$LISTEN_PORT,reuseaddr,fork UDP4:$SS_ADDR:$SS_PORT >> ~/socat-log/$LOG_NAME-udp.log 2>&1 &

```