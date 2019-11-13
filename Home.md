# linux笔记本
## 基础
* 进入该目录 : cd /opt 
* 创建文件夹 : mkdir demo 
* 安装软件 : yum -y

## 界面
* 查看默认的target，执行：
systemctl get-default

* 开机以命令模式启动，执行：
systemctl set-default multi-user.target

* 开机以图形界面启动，执行：
systemctl set-default graphical.target

## dockedr 
* 安装docker : yum install docker
* 关闭docker : systemctl stop docker
* 开机启动docker : systemctl enable docker
* 启动docker : systemctl start docker

