# Memory
Когда `free -m` отличается от `top` и столбец `cache` пуст стоит посмотреть на `sudo slabtop` - это кеш модулей ядра и драйверов. Его можно очистить следующим образом:
```
echo 1 > /proc/sys/vm/drop_caches To free pagecache
echo 2 > /proc/sys/vm/drop_caches To free dentries and inodes
echo 3 > /proc/sys/vm/drop_caches To free pagecache, dentries and inodes
```

# Async
https://www.coursera.org/learn/golang-webservices-1/lecture/Z7AKM/mietody-obrabotki-zaprosov-i-pliusy-nieblokiruiushchiegho-podkhoda