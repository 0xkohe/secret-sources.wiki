# Goのプロファイル
ベンチーマークを起動して、initialize が終わってから下記を実行
go tool pprof -http="0.0.0.0:8001" http://0.0.0.0:6060/debug/pprof/profile

ブラウザで確認
http://localhost:8001/ui/
```	
mainの下に仕込む
go func() {
	log.Println(http.ListenAndServe("0.0.0.0:6060", nil))
}()
```

# MySQLのスロークエリー
mysql コンテナの /var/log/mysql/mysql-slow.sql に出力される
mysqldumpslow -O mysql-slow.sql で集計

isucon9-qualify-docker/docker/mysql/log.cnf
で設定変更


http://gihyo.jp/dev/serial/01/mysql-road-construction-news/0007



kataribe入れてnginxをいれて、./bin/benchmer -target-host=127.0.0.1:80にして、
nginx.confで80を8000へプロキシする設定入れればできる

`cat /path/to/access.log | kataribe`

kataribeのためのnginx設定
https://github.com/matsuu/kataribe
 cat /etc/nginx/nginx.conf 

```
user www-data;
worker_processes auto;
worker_rlimit_nofile 200000;
pid /run/nginx.pid;
include /etc/nginx/modules-enabled/*.conf;
error_log  /var/log/nginx/error.log error;
events {
    worker_connections 200000;
}
http {
    server {
        listen 80 default_server;
        listen [::]:80 default_server;
        client_max_body_size 20M;
    	location / {
            proxy_set_header Host $http_host;
            proxy_pass http://127.0.0.1:8000;
    	}
    }
    log_format with_time '$remote_addr - $remote_user [$time_local] '
                         '"$request" $status $body_bytes_sent '
                         '"$http_referer" "$http_user_agent" $request_time';
    access_log /var/log/nginx/access.log with_time;
#    include       /etc/nginx/mime.types;
#    default_type  application/octet-stream;
#
#    server_tokens off;
#    sendfile on;
#    tcp_nopush on;
#    tcp_nodelay on;
#    keepalive_timeout 120;
#    client_max_body_size 10m;
#
#    access_log /var/log/nginx/access.log;
#
#    # TLS configuration
#    ssl_protocols TLSv1.2;
#    ssl_prefer_server_ciphers on;
#    ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384';
#
#    ssl_certificate /etc/nginx/ssl/cert.pem;
#    ssl_certificate_key /etc/nginx/ssl/privkey.pem;
#
#    # TLS tune up
#    ssl_session_cache shared:SSL:100m;
#    ssl_session_timeout 5m;
#    ssl_buffer_size 1k;
#
#    include conf.d/*.conf;
#    include sites-enabled/*.conf;
}

```