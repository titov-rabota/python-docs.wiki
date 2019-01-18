# Memory
Когда `free -m` отличается от `top` и столбец `cache` пуст стоит посмотреть на `sudo slabtop` - это кеш модулей ядра и драйверов. Его можно очистить следующим образом:
```
echo 1 > /proc/sys/vm/drop_caches To free pagecache
echo 2 > /proc/sys/vm/drop_caches To free dentries and inodes
echo 3 > /proc/sys/vm/drop_caches To free pagecache, dentries and inodes
```