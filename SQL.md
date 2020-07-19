ORのある場所はUNIONを使ったほうが良い  
https://sql-oracle.com/?p=1057

メモリを使うようにする
innodb_buffer_pool_size
innodb_sort_buffer_size

最大同時接続数を増やす
my.cnf
[mysqld]
max_connections = 500
