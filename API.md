In version **2.4.0** added HTTP API. If you build proxy from source, **libmicrohttpd** dependency added. If you want use API you need choice a port where is internal HTTP server will listen for incoming connections.

Example configuration:
```json
"api": {
    "port": 8080,
    "access-token": "Optional Bearer Token used for authorization",
    "worker-id": "Optional proxy name"
}
```
If you prefer use command line options instead of config file, you can use options: `--api-port`, `--api-access-token` and `--api-worker-id`.

### GET / endpoint
```json
{
    "id": "85ae231636d180c3",
    "worker_id": "proxy",
    "version": "2.4.0-dev",
    "kind": "proxy",
    "ua": "xmrig-proxy/2.4.0-dev (Windows NT 10.0; Win64; x64) libuv/1.13.1 gcc/7.1.0",
    "donate": 2,
    "uptime": 274,
    "hashrate": {
        "total": [
            0.0,
            0.0,
            0.0,
            0.0,
            0.0
        ]
    },
    "miners": {
        "now": 1,
        "max": 1
    },
    "upstreams": 1,
    "results": {
        "accepted": 9,
        "rejected": 0,
        "invalid": 0,
        "avg_time": 30,
        "latency": 86,
        "hashes_total": 18000,
        "best": [
            62072,
            16792,
            8239,
            7117,
            3872,
            2776,
            2350,
            2327,
            2076,
            0
        ],
        "error_log": []
    }
}
```