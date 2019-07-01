# Install CentOS
CentOS 安装成功后，很多东西都没有也不能上网，也没有图形界面；

## 0.dd make usb installer.
    $ sudo dd bs=4M if=*.iso of=/dev/sdc1

## 1.上网：确保网线通
运行：dhclient，自动分配ip地址
设置：系统启动后，直接分配ip。打开文件：/etc/sysconfig/network-scripts/ifcfg-xxxx, 设置：ONBOOT=yes。

## 2.设置代理
/etc/yum.conf<br>
添加代理：proxy=http://username:password@yourproxy:8080/ <br>

vi /etc/profile <br>
添加：    <br>
    http_proxy = http://username:password@yourproxy:8080/    <br>
    ftp_proxy = http://username:password@yourproxy:8080/    <br>
    export http_proxy    <br>
    export ftp_proxy    <br>

## 3.注意事项 
CentOS		Ubuntu    <br>
yum	=	apt-get    <br>

### 3.1 更换yum源的位置
    1>备份:$mv /etc/yum.repos.d/CentOS-Base.repo /etc/yum.repos.d/CentOS-Base.repo.backup
    2>下载阿里repo：$wget -O /etc/yum.repos.d/CentOS-Base.repo http://mirrors.aliyun.com/repo/Centos-7.repo
    3>$yum makecache, 生成缓存
        http://mirrors.aliyun.com/help/centos

## 4.安装一些常用软件
	yum -y install gcc
	yum -y install g++
	yum -y install cmake
	yum  groupinstall "Development Tools"
	yum groupinstall "Additional Development"

## 5.安装界面
	$sudo  yum groupinstall "GNOME Desktop" "Graphical Administration Tools"

设置系统启动，直接进入centos图像界面
	$sudo ln -sf /lib/systemd/system/runlevel5.target /etc/systemd/system/default.target

	字符界面进入desktop，
$ sudo startx

## 6.在界面设置全局代理
	# ls -la .bash*
	在.bashrc文件中添加代理
	firefox设置代理

	代理设置了，如果还是不起作用，再运行dhclient，或者重启。

## 7.安装codeblocks
	1> yum install gtk2*
	2> wxGTK: 官网下载，解压，
		./configure 
		make -8j && make install
		如果有问题：参考：http://wiki.codeblocks.org/index.php/Installing_Code::Blocks_from_source_on_Linux
	3> 下载codeblocks的源码，解压，进入
		./boostrap
		./configure
		make -j && make install
		有问题参考：http://wiki.codeblocks.org/index.php/Installing_Code::Blocks_from_source_on_Linux

## 8. 如果如果用ssh连接到linux，说明linux系统中没有安装openssh-server
	ubuntu: $ sudo apt-get install openssh-server

## 9. Can't mount windows format usb. tip: mount: unknown filesystem type 'ntfs'
    $ yum install epel-release -y
    $ yum install ntfs-3g -y
