sudo apt-get install libtool autoconf pkg-config

Update Openssl for lib event 

https://www.howtoforge.com/tutorial/how-to-install-openssl-from-source-on-linux/

```
cd /usr/local/src/
wget https://www.openssl.org/source/openssl-1.1.1d.tar.gz
tar -xf openssl-1.1.1d.tar.gz
cd openssl-1.1.1d

openssl version -a

./config --prefix=/usr/local/ssl --openssldir=/usr/local/ssl shared zlib
make
make install

cd /etc/ld.so.conf.d/
vi openssl-1.1.1b.conf --- /usr/local/ssl/lib

sudo ldconfig -v

mv /usr/bin/c_rehash /usr/bin/c_rehash.BEKUP
mv /usr/bin/openssl /usr/bin/openssl.BEKUP

ln -s /usr/local/ssl/bin/openssl /usr/bin/openssl

vim /etc/environment

```
PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/usr/local/ssl/bin"
```

which openssl

openssl version -a


```