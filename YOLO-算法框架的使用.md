https://www.cnblogs.com/minsons/p/7905473.html
YOLO 算法框架的使用一（初级）

YOLO官方框架使用C写的，性能杠杠的，YOLO算法，我就不做过多介绍了。先简单介绍一下这个框架如何使用。这里默认是yolo2，yolo1接近过时。
环境 推荐ubuntu 或者centos

YOLO是一个近实时的框架，在1核cpu下，对一张图片的识别大概在6s-12s之间，其实还是在没有缓存的环境下运行的，如果是在摄像头实时采集识别估计也能达到10s左右的处理速度。如果用GPU来处理，当然时间短很多了。在看官网的信息时，有些名词看不太懂，但号称在titanX 上的处理速度是每秒40-60张图片，识别精度为78.6% ；在coco 开发测试集上的voc 2007 上的识别精度为48.1%。这样看来，速度确实很快。

在https://www.youtube.com/上有yolo摄像头实时识别的视频，你可以上去搜索，对于国内的高墙，略表无奈。

1，YOLO原理
关于yolo论文相对复杂，要有足够的耐心去看。这里地址先贴出来:
https://arxiv.org/abs/1612.08242

2,yolo安装
1，安装预备库
      1）安装git 工具
                Yum install git
       2）安装 bunzip2
               yum install -y bzip2
       3 )  安装gcc
              yum install "gcc-c++.x86_64"

2，下载安装包

       1）下载安装包并编译

git clone https://github.com/pjreddie/darknet
cd darknet
make

      2）下载预训练的超参数，也是权重

wget https://pjreddie.com/media/files/yolo.weights

    接下来，我们看一下目录：

   

     3）执行预测

./darknet detect cfg/yolo.cfg yolo.weights data/dog.jpg

   data目录下是图片，输出结果：

 

图片有点重复了，我们看到结果了：

检测到狗的概率为82%

检测到车的概率为28*，其实没有车

检测到kache的概率为64%

检测到自行车的概率为85%

当然概率高的是正确，概率低的确实没有

其实他会生成一张图片，并标识所识别到的物体

Predictions.png 就是生成预测图

我们看看图片：

至此，证明我们已经安装yolo成功了！

 3，图片检测

   1）单图片检测

   单图片检测，我们的已经演示过了：

./darknet detect cfg/yolo.cfg yolo.weights data/dog.jpg

 一般服务运行比较慢6s-12s，开启GPU会快速很多，会生成predictions.png，图中会标识出识别的物体。

 dog.jpg 就是要检测的图片，可以换成其余的试试。

   2）多图片检测
复制代码

./darknet detect cfg/yolo.cfg yolo.weights
layer     filters    size              input                output
    0 conv     32  3 x 3 / 1   416 x 416 x   3   ->   416 x 416 x  32
    1 max          2 x 2 / 2   416 x 416 x  32   ->   208 x 208 x  32
    .......
   29 conv    425  1 x 1 / 1    13 x  13 x1024   ->    13 x  13 x 425
   30 detection
Loading weights from yolo.weights ...Done!
Enter Image Path:

复制代码

多图片检测跟单图片检测是差不多的，只是会不断的提示你输入图片路径进行检测

你可以data/hourses.jpg，

检测完，他继续提示你继续输入图片路径：

终止输入：ctrl + c 就可以退出

   3）设置检测的窗口的阈值

   这个一般没有必要设置，默认阈值是在.25或者以上，当可以通过

   -thresh  <val> 来设置，如果设置为0，则：

./darknet detect cfg/yolo.cfg yolo.weights data/dog.jpg -thresh 0

结果为：

这是完全没有必要的。

4，tiny yolo

  Tiny yolo 是更快的yolo模型，但是准确度很低下，可以慎重考虑使用，参考链接为：

https://pjreddie.com/darknet/imagenet/#reference

你可以试着去用tiny的权重voc集去测试一下：

wget https://pjreddie.com/media/files/tiny-yolo-voc.weights
./darknet detector test cfg/voc.data cfg/tiny-yolo-voc.cfg tiny-yolo-voc.weights data/dog.jpg

虽然精度差了，但是处理速度高度200张每秒

5，通过摄像头实时监测

  通过摄像头实时监测识别，这样可以实时查看测试的结果是怎么样的，但是需要相应的设备来支持，硬件必须有摄像头，同时还要编译CUDA和OPENCV,可以执行以下的命令：

./darknet detector demo cfg/coco.data cfg/yolo.cfg yolo.weights

这样就会在展示每一帧上标识出识别的物体。

需要用openv连接到你电脑的摄像头上，摄像头是否能用不是很大问题；如果你有多个摄像头的话，就必须指定一个摄像头：-c <num>  默认为0 第一摄像头。

如果你有video文件，openCV能够读取video的话，那么可以：

./darknet detector demo cfg/coco.data cfg/yolo.cfg yolo.weights <video file>

可以动态监测，这里建议去翻一下墙，在youtube 看看yolo的视频。

 

参考地址：https://pjreddie.com/darknet/yolo/

论文地址 ：https://arxiv.org/abs/1612.08242

推荐链接：http://blog.csdn.net/qq_14845119/article/details/53589282



6，voc数据集训练模型

1）下载数据集

官网提供一些voc数据，是基于2007年到2012年的，你可以通过以下地址下载到：
复制代码

wget https://pjreddie.com/media/files/VOCtrainval_11-May-2012.tar
wget https://pjreddie.com/media/files/VOCtrainval_06-Nov-2007.tar
wget https://pjreddie.com/media/files/VOCtest_06-Nov-2007.tar
tar xf VOCtrainval_11-May-2012.tar
tar xf VOCtrainval_06-Nov-2007.tar
tar xf VOCtest_06-Nov-2007.tar

复制代码

可以把数据存放到VOCdevkit/目录下

2）生成识别标签

识别标签必须是.txt文件的，具体格式如下：

<object-class> <x> <y> <width> <height>

Object-class 是分类的名称

其余元素是关联到图片的像素，宽和高的

通过下载官网提供的voc_label.py 我们可以快速的生成这一个文件，把他下载到scripts/目录下：

wget https://pjreddie.com/media/files/voc_label.py
python voc_label.py

几分钟后，就会生成相应的文件存放到：

VOCdevkit/VOC2007/labels/ 或者 VOCdevkit/VOC2012/labels/下面：
复制代码

ls
2007_test.txt   VOCdevkit
2007_train.txt  voc_label.py
2007_val.txt    VOCtest_06-Nov-2007.tar
2012_train.txt  VOCtrainval_06-Nov-2007.tar
2012_val.txt    VOCtrainval_11-May-2012.tar

复制代码

我们可以把自己真正要训练的文件合并成一个：

cat 2007_train.txt 2007_val.txt 2012_*.txt > train.txt

3）修改配置指向的数据（Pascal Data）

在cfg/voc.data里配置数据的指向：

1 classes= 20
  2 train  = <path-to-voc>/train.txt
  3 valid  = <path-to-voc>2007_test.txt
  4 names = data/voc.names
  5 backup = backup

<path-to-voc> 就是你数据集的指向

4）下载预训练的卷积的权重

这里用到卷积的权重是imageNet预训练提供：

wget https://pjreddie.com/media/files/darknet19_448.conv.23

你也可以通过下载预训练的Darknet19 448x448 model（https://pjreddie.com/darknet/imagenet/#darknet19_448） 模型来产生你自己的权重，执行下面的命名：

./darknet partial cfg/darknet19_448.cfg darknet19_448.weights darknet19_448.conv.23 23

5）训练模型

./darknet detector train cfg/voc.data cfg/yolo-voc.cfg darknet19_448.conv.23

7,用coco 训练yolo模型

 Coco数据集，我没有用过，具体可以查看http://cocodataset.org/#overview 了解一下

1）获取coco数据集

下载coco的数据集和标签，可直接通过scripts/get_coco_dataset.sh脚本执行：

cp scripts/get_coco_dataset.sh data
cd data
bash get_coco_dataset.sh

这样标签和数据集都有了。

2）配置数据集的指向

在cfg/coco.data配置文件里配置：

1 classes= 80
  2 train  = <path-to-coco>/trainvalno5k.txt
  3 valid  = <path-to-coco>/5k.txt
  4 names = data/coco.names
  5 backup = backup

<path-to-coco>是你的具体路径指向

另外还需要配置你数据集是用于训练不是测试的，默认是测试的配置，在cfg/yolo.cfg:
复制代码

[net]
# Testing
# batch=1
# subdivisions=1
# Training
batch=64
subdivisions=8
....

复制代码

3)训练模型

./darknet detector train cfg/coco.data cfg/yolo.cfg darknet19_448.conv.23

4）启用gpus执行训练，加速

./darknet detector train cfg/coco.data cfg/yolo.cfg darknet19_448.conv.23 -gpus 0,1,2,3

5）训练暂停或者从断点开始训练

./darknet detector train cfg/coco.data cfg/yolo.cfg backup/yolo.backup -gpus 0,1,2,3

8，官方特别声明的

如果你使用他们的框架，必须在注释里说明框架来源，可以直接在注释里粘入下面的注释：
复制代码

@article{redmon2016yolo9000,
  title={YOLO9000: Better, Faster, Stronger},
  author={Redmon, Joseph and Farhadi, Ali},
  journal={arXiv preprint arXiv:1612.08242},
  year={2016}
}

复制代码

参考地址：https://pjreddie.com/darknet/yolo/
