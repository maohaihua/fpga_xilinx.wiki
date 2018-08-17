图形程序安装

运行StartX命令检查是否已安装,若提示未安装则执行:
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
