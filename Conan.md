### Relevant tutorial regarding how to use it

https://www.balena.io/blog/deploying-iot-c-projects-with-conan-and-resin/

### Client setup

```
conan remote add zinnion http://conan.zinnion.com/artifactory/api/conan/conan
conan user -p AP2bzAoJrfMmbWgYKw3ZmFB8GWT -r zinnion admin

docker run --name artifactory -d -v /opt/jfrog/artifactory:/var/opt/jfrog/artifactory -p 80:8081 docker.bintray.io/jfrog/artifactory-cpp-ce:latest -D

conan remote add zinnion https://api.bintray.com/conan/zinnion/cpp
conan user -p 05a8c60750620986cc2c60da466857458aad052d -r zinnion maurodelazeri
```

### Kubernetes

conan remote add zinnion http://conan.zinnion.com/artifactory/api/conan/conan

conan user -p APAPnA3TsrMDzLJtHQjavm579XJ -r zinnion admin



~/.conan/remotes.json

```
 {
     "remotes":[
         {
             "name":"conan-center",
             "url":"https://api.bintray.com/conan/conan/conan-center",
             "verify_ssl":true
         },
         {
             "name":"zinnion",
             "url":"http://conan.zinnion.com/artifactory/api/conan/conan",
             "verify_ssl":false
         }
     ]
}
```

`conan create . zinnion/stable --build missing -s compiler.libcxx=libstdc++11`

**or**

`conan create . zinnion/stable --build missing`

**pkg upload example:**

`conan upload fmt/5.3.0@zinnion/stable -r zinnion`

### Zinnon bintray

https://bintray.com/beta/#/zinnion/cpp?tab=packages

### Clion + conan integration

https://docs.conan.io/en/latest/integrations/clion.html?highlight=server

### Conan build (Clion build)

```
--build missing (if we dont have binaries)

conan install . -s build_type=Debug --install-folder=cmake-build-debug
conan install . -s build_type=Release --install-folder=cmake-build-release
```

### Tips

macos

`CXXFLAGS='-std=c++11' conan create . zinnion/stable --build missing`

https://docs.conan.io/en/latest/reference/conanfile_txt.html

### Packages manual search

https://bintray.com/conan/conan-center


### Conan docs

https://docs.conan.io/en/latest/reference/commands.html

### Conan CE Edition

docker pull docker.bintray.io/jfrog/artifactory-cpp-ce

### Conan relevant packages

https://jfrog.com/open-source/

### Docker

https://github.com/conan-io/conan-docker-tools

`docker run -it --rm conanio/gcc8 /bin/bash`



```
conan-openssl
conan-zlib
conan-boost
conan-bzip2
conan-lz4
conan-lzma
conan-zstd
conan-snappy
conan-asio
conan-libssh2
conan-libcurl
conan-date
conan-gflags
conan-tbb
conan-c-ares
conan-librdkafka
conan-nng
conan-rocksdb
conan-fmt
conan-spdlog
conan-rapidjson
conan-mbedtls
conan-grpc
conan-protobuf
conan-rocksdb
conan-libcurl
conan-libevent
conan-ninja_installer
conan-gyp_installer
conan-libwebsockets
conan-date
conan-cppkafka
conan-libpq
conan-libpqxx
conan-prometheus-cpp
```