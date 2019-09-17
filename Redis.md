`apt-get install -y build-essential tcl hugepages`

`curl -O http://download.redis.io/redis-stable.tar.gz`

`hugeadm --thp-never`

`tar xzvf redis-stable.tar.gz`

`cd redis-stable`

`make`

`make test`

`make install`

`mkdir /etc/redis`

`cp redis.conf /etc/redis`

edit `/etc/redis/redis.conf`

```
supervised systemd

dir /var/lib/redis
```


`touch /etc/systemd/system/redis.service`

```
[Unit]
Description=Redis In-Memory Data Store
After=network.target

[Service]
User=redis
Group=redis
ExecStart=/usr/local/bin/redis-server /etc/redis/redis.conf
ExecStop=/usr/local/bin/redis-cli shutdown
Restart=always

[Install]
WantedBy=multi-user.target
```

`adduser --system --group --no-create-home redis`

`mkdir /var/lib/redis`

`chown redis:redis /var/lib/redis`

`chmod 770 /var/lib/redis`

`systemctl start redis`

`systemctl status redis`

`redis-cli`

`ping`

```
