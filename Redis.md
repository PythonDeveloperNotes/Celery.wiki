## Basic Command

```
$ redis-server
$ brew services start redis
$ brew services stop redis OR redis-cli shutdown
$ brew services restart redis

$ redis-cli ping
PONG

$ redis-cli     
127.0.0.1:6379> ping
PONG
127.0.0.1:6379> quit

$ celery -A App_Myapp worker -l info
```