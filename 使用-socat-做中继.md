
```
export LISTEN_PORT=
export SS_ADDR=
export SS_PORT=
nohup socat TCP4-LISTEN:$LISTEN_PORT,reuseaddr,fork TCP4:$SS_ADDR:$SS_PORT >> /root/hk-gcp-tcp.log 2>&1 &
nohup socat UDP4-LISTEN:$LISTEN_PORT,reuseaddr,fork UDP4:$SS_ADDR:$SS_PORT >> /root/hk-gcp-udp.log 2>&1 &
```