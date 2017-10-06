## Fedora 25 or 26
```bash
sudo dnf install -y git cmake gcc gcc-c++ libuv-static libstdc++-static libuuid-devel libmicrohttpd-devel
git clone https://github.com/xmrig/xmrig-proxy.git
cd xmrig-proxy
mkdir build
cd build
cmake .. -DUV_LIBRARY=/usr/lib64/libuv.a
make
```

## Additional CMake options

* `-DWITH_HTTPD=OFF` Build without built in http server and API.