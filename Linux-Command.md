### 查看版本號
```shell
#Ubuntu 版本
lsb_release -a

#Linux 内核版本
cat /proc/version
```

### 尋找檔案
```shell
find /APP/readyscript/pc2-template/ -name "*.php"
```

### 取得IP
```shell
ifconfig ppp0 | awk '/inet addr/{print substr($2,6)}'
```