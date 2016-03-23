# linux下关闭启动weblogic
## 启动weblogic：
1. 进入目录：/weblogic/wlserver/user_projects/domains/base_domain/bin
1. 执行nohup ./startWebLogic.sh &（nohup的作用是让weblogic启动在后台运行）
1. 查看启动日志：tail -f nohup.out

停止weblocgic：
命令 ./stopWebLogic 一般情况很难关闭，需要杀掉后台进程（经常这样）
查看后台进程
＃ps -ef|grep weblogic 如：
root    28596 28558  2 16:10 pts/1    00:00:18 /opt/Oracle/Middleware/jr。。。。。。。。。
root    28880 28778  0 16:22 pts/2    00:00:00 grep weblogic

杀后台进程 ：# kill -9 28596 即可