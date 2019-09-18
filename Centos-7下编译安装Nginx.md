1.安装软件和第三方库

#yum -y install gcc gcc-c++ automake pcre pcre-devel zlib zlib-devel openssl openssl-devel

2.创建nginx用户

#groupadd nginx

#groupadd nginx

3.下载Nginx压缩包

#wget https://nginx.org/download/nginx-1.14.2.tar.gz     ####若需要下载其他版本，把nginx-1.14.2.tar.gz换成想要的版本即可

4.解压

#tar -zxvf nginx-1.14.2.tar.gz 

#cd nginx-1.14.2

#ll

5.编译安装Nginx

#推荐参数

#./configure --user=nginx --group=nginx --prefix=/usr/local/nginx --http-log-path=/var/log/nginx/access.log --error-log-path=/var/log/nginx/error.log --lock-path=/var/lock/nginx.lock --pid-path=/run/nginx.pid --with-pcre-jit --with-http_ssl_module --with-http_v2_module --with-http_sub_module --with-stream --with-stream_ssl_module

开始编译

#make

安装

#make install

其安装路径为/usr/local/nginx

启动nginx

#./usr/local/nginx/sbin/nginx

查看nginx进程

ps -ef | grep nginx

测试

#curl localhost

返回的是目录/Nginx/html/下的index.html文件，可以使用cat /Nginx/html/index.html命令进行验证。

常用命令 

#nginx -s reload|reopen|stop|quit  #重新加载配置|重启|快速停止|安全关闭nginx

#nginx -V #查看版本，以及配置文件地址