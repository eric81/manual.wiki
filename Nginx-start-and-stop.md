# windows

## 启动
* start nginx
* nginx.exe

## 停止
* nginx.exe -s stop
* nginx.exe -s quit

## 重新载入
* nginx.exe -s reload

# Linux

## 启动
* ```sbin/nginx```

## 停止
* 查看进程   ```ps -ef |grep nginx```
* 从容停止   ```kill -quit 110```
* 快速停止   ```kill -term 110```
* 强制停止   ```kill -9 110```

## 重启
* ```sbin/nginx -s reload```