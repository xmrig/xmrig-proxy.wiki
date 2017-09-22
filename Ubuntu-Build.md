## Ubuntu 16.04 Xenial Xerus
```
sudo apt-get install git build-essential cmake libuv1-dev uuid-dev
git clone https://github.com/xmrig/xmrig-proxy.git
cd xmrig-proxy
mkdir build
cd build
cmake ..
make
```

## Additional CMake options

* `-DUV_LIBRARY=/usr/lib/x86_64-linux-gnu/libuv.a` Use static libuv version.