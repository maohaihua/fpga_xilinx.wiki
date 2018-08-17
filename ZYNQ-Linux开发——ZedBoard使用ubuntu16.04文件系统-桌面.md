https://blog.csdn.net/qq_34322603/article/details/80164783

文件系统用的Koheron提供的ubuntu16.04，将镜像文件解压后可以直接使用文件系统，具体使用命令的命令是fdisk 和mount

文件系统链接：https://www.koheron.com/software-development-kit/documentation/ubuntu-zynq/

此文件系统不带用户桌面，参考了Ubuntu桌面环境安装教程：https://blog.csdn.net/wukai_std/article/details/55048823 

图形程序安装

运行startx命令检查是否已安装,若提示未安装则执行:
sudo apt-get install xinit
环境管理器

GNOME: sudo apt-get install gdm
OR
KDE: sudo apt-get install kdm
OR
Xface: sudo apt-get install xdm
桌面环境

sudo apt-get install Ubuntu-desktop
OR
sudo apt-get install kubuntu-desktop
OR
sudo apt-get install xubuntu-desktop

若网速不佳,或只想体验基本功能可以安装:

核心桌面环境

sudo apt-get install gnome-core
OR
sudo apt-get install kde-core
OR
sudo apt-get install xface4

注意! :若只安装核心环境,可以考虑安装以下常用:软件:

    新立得软件包管理器
    sudo apt-get install synaptic

    无线上网模块
    sudo apt-get install network-manager

    中文支持
    sudo apt-get install language-support-zh

图形界面开启与关闭

    取消自启
    # update-rc.d -f gdm remove

    恢复自启
    # update-rc.d gdm defaults

我安装的桌面是xubuntu-desktop

安装完桌面图形界面后，执行startx并不能成功执行，可能会报错：

/etc/X11/xinit/xserverrc: 3: exec: /usr/bin/X: not found
xinit: giving up
xinit: unable to connect to X server: Connection refused

xinit: server error

遇到此问题执行：sudo apt-get install --no-install-recommends xserver-xorg-core xserver-xorg-input-all xserver-xorg-video-fbdev 此命令

完成后startx 可以看到桌面正常启动了。