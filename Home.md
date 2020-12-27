```
git clone --recursive https://github.com/maxmind/libmaxminddb
cd libmaxminddb && ./bootstrap && ./configure && make -j4 && make install

apt-get install gnutls-dev libsodium-dev pkg-config

wget https://download.libsodium.org/libsodium/releases/libsodium-1.0.18.tar.gz --no-check-certificate \ 
&& tar -zxvf libsodium-1.0.18.tar.gz && cd libsodium-1.0.18 \ 
&& ./configure && make -j$(nproc) && make install

git clone https://github.com/redis/hiredis.git
cd hiredis
make -j$(nproc) REQUIRE_CUSTOM_LIBRARIES_opt=1 static
make install

git clone https://github.com/sewenew/redis-plus-plus
cd redis-plus-plus
cmake . -DCMAKE_BUILD_TYPE=Release -DREDIS_PLUS_PLUS_CXX_STANDARD=17
make -j$(nproc) REQUIRE_CUSTOM_LIBRARIES_opt=1 static
make install

git clone  https://github.com/grpc/grpc.git
cd grpc
git checkout tags/v1.28.1
git submodule update --init
make -j$(nproc) REQUIRE_CUSTOM_LIBRARIES_opt=1 static
make install

or 

cmake .. -DgRPC_INSTALL=ON -DCMAKE_BUILD_TYPE=Release -DgRPC_PROTOBUF_PROVIDER=package -DgRPC_SSL_PROVIDER=package -DgRPC_ZLIB_PROVIDER=package


CXXFLAGS="$CXXFLAGS -fPIC"

git clone  https://github.com/protocolbuffers/protobuf.git
cd protobuf
git checkout tags/v3.11.4
git submodule update --init --recursive
./autogen.sh
mkdir cmake/build
cd cmake/build
cmake .. -Dprotobuf_WITH_ZLIB=ON -Dprotobuf_MSVC_STATIC_RUNTIME=ON
make -j$(nproc)
make install


download boost
tar -zxvf boost_1_73_0.tar.gz
cd boost_1_73_0
./b2 --target=static
./b2 install


git clone https://github.com/warmcat/libwebsockets.git
cd libwebsockets
cmake . -DLWS_WITH_SHARED=OFF -DLWS_WITH_SSL=ON
make -j$(nproc)
make install

### Go for this
apt-get install libncurses5-dev bison
wget https://downloads.mariadb.com/MariaDB/mariadb-10.5.4/source/mariadb-10.5.4.tar.gz && tar -zxvf mariadb-10.5.4.tar.gz && cmake . -DCMAKE_BUILD_TYPE=Release && make -j$(nproc) && make install

git clone https://github.com/mariadb-corporation/mariadb-connector-c.git
cd mariadb-connector-c
cmake . 
make -j$(nproc)
make install
cmake . -DCMAKE_BUILD_TYPE=Release

git clone https://github.com/oneapi-src/oneTBB.git
cd oneTBB
make

for static make extra_inc=big_iron.inc

#sudo find . -name libtbb* | while read line;do sudo cp $line /usr/local/lib;done
#sudo cp -r include/tbb /usr/local/include/

git clone https://github.com/cpp-redis/cpp_redis.git
cd cpp_redis
git submodule init && git submodule update
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)
make install


git clone https://github.com/gabime/spdlog.git
cd spdlog && mkdir build && cd build
cmake .. 
make -j$(nproc)
make install


sudo apt-get install libgtest-dev
git close https://github.com/Thalhammer/jwt-cpp.git
cd jwt-cpp
cmake .
make -j$(nproc)
make install

git clone https://github.com/gabime/spdlog.git
cd spdlog && mkdir build && cd build
cmake .. && make -j


git clone https://github.com/zeromq/libzmq.git
cd libzmq && mkdir build && cd build
cmake .. && make -j$(nproc) && make install

git clone https://github.com/zeromq/cppzmq.git
cd cppzmq && mkdir build && cd build
cmake .. && make -j$(nproc) && make install

git clone https://github.com/Tencent/rapidjson.git
cd rapidjson && mkdir build && cd build
cmake .. && make -j$(nproc) && make install

git clone https://github.com/HowardHinnant/date.git
cd date && mkdir build && cd build
cmake .. && make -j$(nproc) && make install

git clone https://gitlab.com/libeigen/eigen.git
cd eigen && mkdir build && cd build
cmake .. && make -j$(nproc) && make install

git clone https://gitlab.com/libeigen/math.git
cd math; make -j4 -f math/make/standalone math-libs
cp -r stan /usr/local/include/
cd /usr/local/include
sudo ln -sf eigen3/Eigen Eigen
sudo ln -sf eigen3/unsupported unsupported

https://computing.llnl.gov/projects/sundials/sundials-software
cd eigen && mkdir build && cd build
cmake .. && make -j$(nproc) && make install
```