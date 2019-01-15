### redis安装配置  
菜鸟教程：http://www.runoob.com/redis/redis-tutorial.html  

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
修改安装目录下的配置文件：redis.cof，这个是默认配置文件。  
修改如下，daemonize 意为开启守护进程，如此可后台运行  
bind 为绑定的IP地址，只能绑定本机的地址，0.0.0.0是监听本机所有IP  
详见：https://blog.csdn.net/a578977626/article/details/78202202  
```  
daemonize yes  
bind 0.0.0.0 
```  
 
其他配置的相关解释：http://www.runoob.com/redis/redis-conf.html  
安装如下语句运行可加载特定配置文件  
``` 
src/redis-server redis.conf
```  

3. 使用redis客户端测试  
```  shell
src/redis-cli  # 进入本机redis客户端
ping  # 测试联通
CONFIG GET *  # 获取所有配置项，*可替换为某一具体配置项
```  

4. 密码验证  
通过以下命令查看是否设置了密码验证,并进行修改  
```  shell
CONFIG get requirepass  # 查看是否设置密码验证，默认为空，即没有设置
CONFIG set requirepass "password"  # 设置密码
AUTH password  # 验证密码
```   

### redis使用  
1. 登录redis客户端, host默认为127.0.0.1  
``` shell
redis-cli -h host -p port -a password
```  
2. 选择数据库  
``` shell
SELECT index  # 默认是0号数据库  
```    
3. 基本数据类型——键（key)的相关操作  
菜鸟教程：http://www.runoob.com/redis/redis-keys.html  
方法概括：GET 、SET 、DEL 、EXISTS 、GETSET...  
4. 

 
