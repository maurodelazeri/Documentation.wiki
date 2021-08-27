`apt-get update && apt-get upgrade -y && sudo apt-get -y dist-upgrade`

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

vm.swappiness = 1
net.ipv4.ip_forward = 1
net.nf_conntrack_max = 1000000
net.ipv4.conf.all.promote_secondaries = 1
net.ipv4.conf.default.promote_secondaries = 1
net.ipv4.conf.all.rp_filter = 0
net.ipv4.conf.default.rp_filter = 0
net.core.rmem_max = 8388608
net.core.wmem_max = 8388608
net.core.rmem_default = 2097152
net.core.wmem_default = 2097152
net.ipv4.tcp_rmem = 4096        2097152 8388608
net.ipv4.tcp_wmem = 4096        2097152 8388608
net.ipv4.tcp_mem = 8192 4194304 16777216
net.core.netdev_max_backlog = 2500
net.ipv4.tcp_syncookies = 1
net.ipv4.tcp_timestamps = 1
net.ipv4.tcp_window_scaling = 1
net.ipv4.icmp_echo_ignore_broadcasts = 1
net.ipv4.conf.default.arp_ignore = 1
net.ipv4.conf.default.arp_announce = 2
net.ipv4.conf.all.arp_ignore = 1
net.ipv4.conf.all.arp_announce = 2
net.netfilter.nf_conntrack_max=800000

net.ipv4.tcp_syncookies = 1
net.ipv4.tcp_timestamps = 1
net.ipv4.tcp_fin_timeout = 30
net.ipv4.tcp_tw_reuse = 1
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