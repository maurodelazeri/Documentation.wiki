`apt-get update && apt-get upgrade -y && sudo apt-get dist-upgrade`

ulimit -n

```
/etc/security/limits.conf

*    soft nofile 1000000
*    hard nofile 1000000
root soft nofile 1000000
root hard nofile 1000000
```

```
/etc/systemd/user.conf
DefaultLimitNOFILE=65535
```

```
/etc/pam.d/common-session

session required pam_limits.so
```

```
/etc/pam.d/common-session-noninteractive

session required pam_limits.so
```

```
/etc/sysctl.conf

net.ipv4.conf.all.arp_notify = 1
vm.overcommit_memory = 1
net.core.somaxconn=61440

net.netfilter.nf_conntrack_tcp_timeout_close_wait = 60
net.netfilter.nf_conntrack_tcp_timeout_fin_wait = 60
net.netfilter.nf_conntrack_tcp_timeout_time_wait = 60
net.netfilter.nf_conntrack_max = 524288

```

```
sysctl -w vm.overcommit_memory=1
sysctl -w net.ipv4.conf.all.arp_notify=1
sysctl -w net.core.somaxconn=61440
```

```
echo never > /sys/kernel/mm/transparent_hugepage/enabled
```

```
systemctl daemon-reexec
```

```
swapoff -a

comment fstab that refers to swap

Ex: #/swap.img      none    swap    sw      0       0
```