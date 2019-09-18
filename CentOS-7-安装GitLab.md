一.安装并配置必要的依赖关系

1.安装ssh

yum install -y curl policycoreutils-pythonopenssh-server

2.将SSH服务设置成开机自启动，安装命令：

systemctl enable sshd

3.启动SSH服务，安装命令：

sudo systemctl start sshd

4.开启防火墙，安装命令：

service firewalld  start

5.添加http服务到firewalld,pemmanent表示永久生效，若不加--permanent系统下次启动后就会失效。

firewall-cmd --permanent --add-service=http

6.重启防火墙，安装命令：

systemctl reload firewalld

7.安装Postfix以发送通知邮件，安装命令:

yum install postfix

8.将postfix服务设置成开机自启动，安装命令:

systemctl enable postfix

9.启动postfix，安装命令：

systemctl start postfix

二、添加GitLab仓库,并安装到服务器上

1.Yum安装GitLab

curl -sS http://packages.gitlab.cc/install/gitlab-ce/script.rpm.sh | sudo bash

2.安装GitLab社区版

yum install -y gitlab-ce

3.安装成功后会看到gitlab-ce打印了LOGO图形

三、配置GitLab站点Url

1.vim /etc/gitlab/gitlab.rb

# external_url 'http://192.168.145.134'

这里我将GitLab站点Url修改为IP,根据自己需求来即可

四、启动并访问GitLab

1.重新配置并启动

# gitlab-ctl reconfigure

完成后将会看到如下输出

Running handlers:
Running handlers complete
Chef Client finished, 528/1396 resources updated in 07 minutes 26 seconds
gitlab Reconfigured!

2.访问GitLab

将设置的域名DNS解析到服务器IP，或者修改本地host将域名指向服务器IP。

访问：http://192.168.145.134/
这时候会提示为管理员账号设置密码。管理员账号默认username是root。
设置完成之后即可使用root账号登录，登陆后会进入欢迎界面。

五、gitlab-ctl常用命令介绍

命令	说明

check-config	检查在gitlab中是否有任何配置。在指定版本中删除的rb

deploy-page	安装部署页面

diff-config	将用户配置与包可用配置进行比较

remove-accounts	删除所有用户和组

upgrade	升级

service-list	查看所有服务

once	如果GitLab服务停止了就启动服务，如果已启动就不做任何操作

restart	重启GitLab服务

start	如果GitLab服务停止了就启动服务，如果已启动就重启服务

stop	停止GitLab服务

status	查看GitLab服务状态

reconfigure	reconfigure重新配置GitLab并启动
