### redis安装  
1. 下载解压  

``` 
wget http://redis.googlecode.com/files/redis-2.4.8.tar.gz
tar xzf redis-2.4.8.tar.gz
cd redis-2.4.8
make
``` 
make前要确认安装了gcc，如果没有安装，则使用如下进行安装  
```  
zypper install gcc
```  
这样就安装成功了，在redis安装目录下运行如下语句，即可运行
```
src/redis-server
```  

2. 配置redis，后台运行  

