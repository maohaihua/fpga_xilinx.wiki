https://blog.csdn.net/lulugay/article/details/83242883
SDSoC软硬件协同设计流程系列——4.搭建SDSoC Platform

https://blog.csdn.net/long_fly/article/details/78815047
ZYNQ跑系统 系列（三） SDsoc方式移植linux

https://blog.csdn.net/humanplus/article/details/76417677

xfOpenCV 是Xilinx针对Opencv做的一个加速库，目前只在支持reVISION的ZCU102平台上做过评估，哪假如其他平台想要使用这个库，我们应该怎么做呢？下面以ZedBoard为例来细说这个过程，由于我的系统是Linux，所以这里主要以命令行的方式来操作。

1、 正确安装Xilinx2017.1，详细过程这里不再赘述

2、下载zcu102_es2_reVISION包，并解压到相应工作目录下，打开命令行输入命令：

export  SYSROOT= ${zcu102_es2_reVISION_path}/sw/aarch64-linux-gnu/sysroot  

3、下载xfOpencv库，输入命令： 

 git clone https://github.com/Xilinx/xfopencv.git   

4、进入xfopencv/examples目录：cd  xfopencv/examples ，该目录的每一个文件夹都是一个加速示例，部分如下所示：


5、进入其中一个示例，如: cd  accumulate，该目录文件结构如下所示：


6、修改Makefile文件，把变量PLATFORM修改成  PLATFORM = zed  ，保存修改

7、输入命令：make 

如果出现“/bin/sh: 1: sds++: not found” 这个错误，说明没有把sds++这个命令加入到环境变量中，手动加一下即可，如：source  ${your_xilinx2017.1_path}/sdsoc/SDx/2017.1/settings64.sh 。

如果出现“zcu102_es2_reVISION/sw/aarch64-linux-gnu/sysroot/usr/lib/crt1.o: file not recognized: 不可识别的文件格式” 错误，说明平台是不兼容的，因为zcu102的arm处理器是Cortex-A53，64位架构，而ZedBoard的arm处理器是Cortex-A9，32位架构，所以需要把${zcu102_es2_reVISION_path}/sw/aarch64-linux-gnu/sysroot/usr/lib/  和 ${zcu102_es2_reVISION_path}/sw/aarch64-linux-gnu/sysroot/usr/lib下所需要用到的库换成32版本的即可。简单做法如下：

1)cd ${zcu102_es2_reVISION_path}/sw/aarch64-linux-gnu/sysroot/

2)cp -r lib lib64 ;  cd lib

3)cp -r  {yout_xilinx2017.1_path}/sdsoc/SDx/2017.1/SDK/gnu/aarch32/lin/gcc-arm-linux-gnueabi/arm-linux-gnueabihf/libc/lib*  .

4)cd ../usr

5)cp -r lib lib64 ; cd lib

6)cp -r {yout_xilinx2017.1_path}/sdsoc/SDx/2017.1/SDK/gnu/aarch32/lin/gcc-arm-linux-gnueabi/arm-linux-gnueabihf/libc/usr/lib*  .

7)opencv相应的动态链接库也是64位，因此需要手动生成32位版本的，具体做法参考 http://blog.csdn.net/luotuo44/article/details/8958990

8)将opencv重新生成32位的动态链接库copy过来即可

做完上述修改之后重新编译即可，有个问题需要注意的是，在Makefile文件中，LLIBS变量指定很多链接库(所有示例中这个变量的值都一样，估计是为了偷懒)，如“LLIBS = -lopencv_imgcodecs -lopencv_core -llzma -ltiff -lpng16 -lz -ljpeg -lopencv_imgproc -ldl -lrt -lwebp -lopencv_features2d -lopencv_flann ” ，但在本示例中“LLIBS= -lopencv_core -lopencv_imgproc -lopencv_imgcodecs -ldl ” 即可 ，这样可以不用将其他一些不需要的库都转成32位的才能通过编译。

8、将生成的sd_card的所有文件和相关的动态链接库拷贝到sdcard，然后进行测试。    
--------------------- 
作者：HumanPlus 
来源：CSDN 
原文：https://blog.csdn.net/humanplus/article/details/76417677 
版权声明：本文为博主原创文章，转载请附上博文链接！



对于ZYNQ MPSoC有以下几个文件，

1.FSBL

这个FSBL跟zynq-7000的fsbl是一样的，用户可以选择用cortex-a53制作启动的fsbl文件，也可以选择用cortex-r5来制作启动的fsbl文件。

2.PMUFW （pmufw.elf）

PMU的配置文件，但这个不是必须的，用户是可选的，MPSOC有LPD.FPD.PL三路电源轨，PMU是为了更好的管理电源和控制功耗，一般情况下，大部分客户不需要修改这个elf文件，这个文件不是制作BOOT.bin必须要的。

3.ARM Trusted Firmware(bl31.elf)

ARM Trusted Firmware文件，是一个arm加密固件，用户根据需要来定制，这个文件不是制作BOOT.bin必须要的。

4.PL bitstream（design_1_wrapper.bit）

这是FPGA端的bit配置文件，用户根据自己的需要来配置bit文件，这个文件不是制作BOOT.bin必须要的。

5.uboot（u-boot.elf）

uboot文件，目前我使用的是version是2016.7，制作BOOT.bin需要这个文件。

6.image.ub

这个文件是由petalinux-package –image 打包kernel rootfs device-tree这个三个文件合成的image.ub文件，也就是说，当你启动mpsoc的时候，你最终只需要两个文件BOOT.bin image.ub。