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

### Kernel

```
apt-get install build-essential linux-source bc kmod cpio flex cpio libncurses5-dev bison
apt-get install libelf-dev libssl-dev
wget https://cdn.kernel.org/pub/linux/kernel/v5.x/linux-5.2.8.tar.xz
tar xf linux-5.2.8.tar.xz
cd linux-5.2.8
cp /boot/config-4.19.0-0.bpo.5-amd64 .config
```

```
make[4]: *** No rule to make target 'debian/certs/debian-uefi-certs.pem', needed by 'certs/x509_certificate_list'.  Stop.

I edited my .config, removing CONFIG_SYSTEM_TRUSTED_KEYRING and CONFIG_SYSTEM_TRUSTED_KEYS and re-ran make oldconfig and make clean.

http://perlun.eu.org/en/2018/07/08/linux-kernel-compilation-as-a-benchmark-tool
```


### Applying patches

https://www.kernel.org/doc/html/v4.10/process/applying-patches.html
