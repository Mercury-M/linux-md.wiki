# linux笔记本
## 基础
* cd ： cd /opt //进入该目录
* mkdir ： mkdir demo //创建文件夹

## 界面
* 查看默认的target，执行：
systemctl get-default

* 开机以命令模式启动，执行：
systemctl set-default multi-user.target

* 开机以图形界面启动，执行：
systemctl set-default graphical.target

