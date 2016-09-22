linux mysql卸载、安装(rpm 方式)  

1、卸载
	1) 检查mysql状态：service mysql status
             linux mysq卸载、安装(rpm 方式) - 冰河 - 绝对零度
        2) 停止mysql：service mysq stop
        3) 查看已安装的mysql包：rpm -qa | grep -i mysql
             linux mysq卸载、安装(rpm 方式) - 冰河 - 绝对零度
        4) 删除已安装的mysql包：rpm -ev 包名
        5) 查看mysq残余文件夹：find / -name mysql
            linux mysq卸载、安装(rpm 方式) - 冰河 - 绝对零度
 
        6) 删除mysql残余文件夹

2、安装
	1) 安装server端：rpm -ivh ***.rpm
             安装好后会随机生成root密码，保存在/root/.mysql_secret文件中
             linux mysq卸载、安装(rpm 方式) - 冰河 - 绝对零度
        2)  启动mysql：/etc/rc.do/init.d/mysql start
        3)  安装client端：rpm -ivh ***.rpm
        4)  登陆mysql命令行：mysql -u root -p
        4)  修改root密码：SET PASSWORD FOR 'root'@'localhost' = PASSWORD('newpass');
        5)  授权远程登录：grant all PRIVILEGES on *.* to 'root' identified by 'password' WITH GRANT OPTION;