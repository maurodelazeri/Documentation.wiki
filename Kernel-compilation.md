
### Kernel

https://linuxhint.com/how-to-upgrade-kernel-of-debian-9-stretch-from-source/


```
apt-get install build-essential linux-source bc kmod cpio flex cpio libncurses5-dev bison
apt-get install libelf-dev libssl-dev
wget https://cdn.kernel.org/pub/linux/kernel/v5.x/linux-5.2.8.tar.xz
tar xf linux-5.2.8.tar.xz
cd linux-5.2.8
```


### Attention

```
cp /boot/config-4.19.0-0.bpo.5-amd64 .config
```

```
make menuconfig
make -j`nproc` deb-pkg
```

### Debian 10

https://wiki.debian.org/BuildADebianKernelPackage

```
make menuconfig`
make -j`nproc` bindeb-pkg
```

```
dpkg -i ../linux-*.deb

```

```
make[4]: *** No rule to make target 'debian/certs/debian-uefi-certs.pem', needed by 'certs/x509_certificate_list'.  Stop.

I edited my .config, removing CONFIG_SYSTEM_TRUSTED_KEYRING and CONFIG_SYSTEM_TRUSTED_KEYS and re-ran make oldconfig and make clean.

http://perlun.eu.org/en/2018/07/08/linux-kernel-compilation-as-a-benchmark-tool
```


### Applying patches

https://www.kernel.org/doc/html/v4.10/process/applying-patches.html
