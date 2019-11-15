# linux笔记本(centos 7)
## 基础
* 进入该目录 : cd /opt 
* 创建文件夹 : mkdir demo 
* 复制文件 : cp
* 远程复制 : scp -r(文件)
* 安装软件 : yum -y
* 进程管理 : ps -aux
* 强制关闭进程 : kill -9 id
* 查看端口 ：netstat -anp |grep 8080
* 查看cpu : top
* 设置时间 : timedatectl set-timezone Asia/Shanghai
* 修改主机名 : hostnamectl set-hostname master

## 界面
* 查看默认的target，执行：
systemctl get-default

* 开机以命令模式启动，执行：
systemctl set-default multi-user.target

* 开机以图形界面启动，执行：
systemctl set-default graphical.target

## docker
**(安装后注意报错修改/etc/syscofig/docker OPTIONS='--selinux-enabled=false --log-driver=journald)** 
* 安装docker : yum install docker
* 关闭docker : systemctl stop docker
* 开机启动docker : systemctl enable docker
* 启动docker : systemctl start docker
* 添加国内镜像地址 : cat << EOF > /etc/docker/daemon.json
{"insecure-registries":["registry-agan :5000","https://omp33sOg.mirror.aliyuncs.com"]}
EOF

## 网卡
位置 ： /etc/sysconfig/network-scripts

## SSH
防止ssh超时 ：
* 修改server端的etc/ssh/sshd_config
ClientAliveInterval 60 ＃server每隔60秒发送一次请求给client，然后client响应，从而保持连接
ClientAliveCountMax 3 ＃server发出请求后，客户端没有响应得次数达到3，就自动断开连接，正常情况下，client不会不响应

* 修改client端的etc/ssh/ssh_config添加以下：（在没有权限改server配置的情形下）
ServerAliveInterval 60 ＃client每隔60秒发送一次请求给server，然后server响应，从而保持连接
ServerAliveCountMax 3  ＃client发出请求后，服务器端没有响应得次数达到3，就自动断开连接，正常情况下，server不会不响应

## 防火墙
* 开机不启动防护墙 ：systemctl disable firewalld
* 关闭防火墙 : systemctl stop firewalld

## SELinux
(Security-Enhanced Linux,安全增强型,它是一个 Linux 内核模块，也是 Linux 的一个安全子系统) 
* sed -i 's/SELINUX=enforcing/SELINUX-disabled/g' /etc/selinux/config
* setenforce 0

## k8s安装
* 安装本地k8s rpm : yum install local *.rpm
* 修改kubelet设置使用cgroupfs : sed -i "s/cgroup-driver=systemd/cgroup-driver=cgroupfs/g" /etc/systemd/system/kubelet.service.d/10-kubeadm.conf
* 重启daemon : systemctl daemon-reload
* 重启kubelet : systemctl restart kubelet
* 关闭swap : swapoff -a
* swap一行注释 : vi /etc/fstab


