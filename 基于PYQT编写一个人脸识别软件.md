https://blog.csdn.net/hongbin_xu/article/details/76284134

基于python的开源人脸识别库，且其离线识别率高达99.38%，于是上网搜了搜。
网上相关的中文文章基本都是一样的，且都是从github上的英文版本介绍翻译过来的，所以我就直接看github上的介绍了。（github链接）
简介

该库可以通过python或者命令行即可实现人脸识别的功能。使用dlib深度学习人脸识别技术构建，在户外脸部检测数据库基准（Labeled Faces in the Wild）上的准确率为99.38%。
在github上有相关的链接和API文档。
这里写图片描述
在下方为提供的一些相关源码或是文档。当前库的版本是v0.2.0，点击docs可以查看API文档，我们可以查看一些函数相关的说明等。
这里写图片描述
安装配置

安装配置很简单，按照github上的说明一步一步来就可以了。

根据你的python版本输入指令：

pip install face_recognition

    1

或者

pip3 install face_recognition

    1

正常来说，安装过程中会出错，会在安装dlib时出错，可能报错也可能会卡在那不动。因为pip在编译dlib时会出错，所以我们需要手动编译dlib再进行安装。
github上给的解决办法的链接需要翻墙才能访问，都懂得。(¬ -̮ ¬)
先进入网页代理：https://mm.ww.rrjs.pw/
在网页中输入：https://gist.github.com/ageitgey/629d75c1baac34dfa5ca2a1928a7aeaf
按照它给出的解决办法：
1、先下载下来dlib的源码。

git clone https://github.com/davisking/dlib.git

    1

2、编译dlib。

cd dlib
mkdir build
cd build
cmake .. -DDLIB_USE_CUDA=0 -DUSE_AVX_INSTRUCTIONS=1
cmake --build

    1
    2
    3
    4
    5

3、编译并安装python的拓展包。

cd ..
python3 setup.py install --yes USE_AVX_INSTRUCTIONS --no DLIB_USE_CUDA

    1
    2

注意：这个安装步骤是默认认为没有GPU的，所以不支持cuda。
在自己手动编译了dlib后，我们可以在python中import dlib了。
之后再重新安装，就可以配置成功了。
根据你的python版本输入指令：

pip install face_recognition

    1

或者

pip3 install face_recognition

    1

安装成功之后，我们可以在python中正常import face_recognition了。
这里写图片描述
编写人脸识别程序

编写py文件：

# -*- coding: utf-8 -*-
# 

# 检测人脸
import face_recognition
import cv2

# 读取图片并识别人脸
img = face_recognition.load_image_file("silicon_valley.jpg")
face_locations = face_recognition.face_locations(img)
print face_locations

# 调用opencv函数显示图片
img = cv2.imread("silicon_valley.jpg")
cv2.namedWindow("原图")
cv2.imshow("原图", img)

# 遍历每个人脸，并标注
faceNum = len(face_locations)
for i in range(0, faceNum):
    top =  face_locations[i][0]
    right =  face_locations[i][1]
    bottom = face_locations[i][2]
    left = face_locations[i][3]

    start = (left, top)
    end = (right, bottom)

    color = (55,255,155)
    thickness = 3
    cv2.rectangle(img, start, end, color, thickness)

# 显示识别结果
cv2.namedWindow("识别")
cv2.imshow("识别", img)

cv2.waitKey(0)
cv2.destroyAllWindows()

    1
    2
    3
    4
    5
    6
    7
    8
    9
    10
    11
    12
    13
    14
    15
    16
    17
    18
    19
    20
    21
    22
    23
    24
    25
    26
    27
    28
    29
    30
    31
    32
    33
    34
    35
    36
    37
    38

注意：这里使用了python-opencv，一定要配置好了opencv才能运行成功。

运行结果：
程序会读取当前目录下指定的图片，然后识别其中的人脸，并标注每个人脸。
（使用图片来自美剧硅谷）
这里写图片描述
编写人脸比对程序

首先，我在目录下放了几张图片：
这里写图片描述
这里用到的是一张乔布斯的照片和一张奥巴马的照片，和一张未知的照片。
编写程序：

# 识别图片中的人脸
import face_recognition
jobs_image = face_recognition.load_image_file("jobs.jpg");
obama_image = face_recognition.load_image_file("obama.jpg");
unknown_image = face_recognition.load_image_file("unknown.jpg");

jobs_encoding = face_recognition.face_encodings(jobs_image)[0]
obama_encoding = face_recognition.face_encodings(obama_image)[0]
unknown_encoding = face_recognition.face_encodings(unknown_image)[0]

results = face_recognition.compare_faces([jobs_encoding, obama_encoding], unknown_encoding )
labels = ['jobs', 'obama']

print('results:'+str(results))

for i in range(0, len(results)):
    if results[i] == True:
        print('The person is:'+labels[i])

    1
    2
    3
    4
    5
    6
    7
    8
    9
    10
    11
    12
    13
    14
    15
    16
    17
    18

运行结果：
这里写图片描述
识别出未知的那张照片是乔布斯的。
摄像头实时识别

代码：

# -*- coding: utf-8 -*-
import face_recognition
import cv2

video_capture = cv2.VideoCapture(1)

obama_img = face_recognition.load_image_file("obama.jpg")
obama_face_encoding = face_recognition.face_encodings(obama_img)[0]

face_locations = []
face_encodings = []
face_names = []
process_this_frame = True

while True:
    ret, frame = video_capture.read()

    small_frame = cv2.resize(frame, (0, 0), fx=0.25, fy=0.25)

    if process_this_frame:
        face_locations = face_recognition.face_locations(small_frame)
        face_encodings = face_recognition.face_encodings(small_frame, face_locations)

        face_names = []
        for face_encoding in face_encodings:
            match = face_recognition.compare_faces([obama_face_encoding], face_encoding)

            if match[0]:
                name = "Barack"
            else:
                name = "unknown"

            face_names.append(name)

    process_this_frame = not process_this_frame

    for (top, right, bottom, left), name in zip(face_locations, face_names):
        top *= 4
        right *= 4
        bottom *= 4
        left *= 4

        cv2.rectangle(frame, (left, top), (right, bottom), (0, 0, 255),  2)

        cv2.rectangle(frame, (left, bottom - 35), (right, bottom), (0, 0, 255), 2)
        font = cv2.FONT_HERSHEY_DUPLEX
        cv2.putText(frame, name, (left+6, bottom-6), font, 1.0, (255, 255, 255), 1)

    cv2.imshow('Video', frame)

    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

video_capture.release()
cv2.destroyAllWindows()

    1
    2
    3
    4
    5
    6
    7
    8
    9
    10
    11
    12
    13
    14
    15
    16
    17
    18
    19
    20
    21
    22
    23
    24
    25
    26
    27
    28
    29
    30
    31
    32
    33
    34
    35
    36
    37
    38
    39
    40
    41
    42
    43
    44
    45
    46
    47
    48
    49
    50
    51
    52
    53
    54
    55

识别结果：
我直接在手机上百度了几张图试试，程序识别出了奥巴马。
这里写图片描述

这里写图片描述

这个库很cool啊！

————————————————2017.10.19————————————————–

我自己后来还基于这个库编写了一个小软件，实现了前面的博文中提到的功能。
传送门：基于PYQT编写一个人脸识别软件

————————————————2017.11.3————————————————–
由于很多人问我有关安装dlib时碰到的问题。直接用pip安装会出错，需要我们自己编译安装。自己编译也费不了多少力。
所以这里分享一下Ubuntu下安装dlib的过程：

    安装相关依赖包

sudo apt-get install libboost-python-dev cmake  

    1

    下载dlib源码。（目前最新版本是19.7）
    github下载链接：https://github.com/davisking/dlib
    官网也有下载：http://dlib.net/

    接下来开始编译。
    到dlib中找到setup.py， 运行进行安装。

python setup.py install

    1

会先自动编译dlib的c++库。
这里写图片描述
随后安装到python。
这里写图片描述
可以正常导入dlib了。
这里写图片描述

————————————————2018.2.10————————————————–
face_recognition库的性能还是有较多限制，所以我后来又在空闲时间基于dlib重新写了一个软件，相对之前的那个效果会好一点。没有用face_recognition库，它的速度相对比较慢，而且打包也会遇到一些比较奇葩的问题。 

以前在博客：基于PYQT编写一个人脸识别软件 中给出了我自己用PYQT编写的一个小软件。鉴于使用的是开源库——face_recogniton，尽管使用很简单，但是还有些问题，比如：识别黄种人时效果不好，运行速度较慢等等。
有一点还需要说明，face_recogntion的底层是dlib机器学习库，换种想法我们也可以使用dlib的一些基础功能自己编写出一些类似face_recogntion库提供的功能。
我自己基于dlib库重新写了一个新的软件，性能上相对会比原来使用face_recognition好一些。
环境依赖

    dlib机器学习库。安装教程：https://www.pyimagesearch.com/2017/03/27/how-to-install-dlib/?spm=5176.100239.blogcont336184.15.b7697a079ArIo。Linux下相对安装更容易一些，Windows下要自行配置好boost库，稍微会麻烦一点。
    OpenCV(python)。图像处理必备，没什么说的。
    PyQt4。GUI界面是基于PYQT编写的，界面设计上我没有花太多功夫，直接在QT Designer设计，然后用eric编译生成的。
    一些常用库：比如numpy、webbrowser、pickle等等，如果少了用pip装就可以了。
    软件是基于Python2编写的，尽管尽量注意了py2和py3的兼容问题，但在python3不保证一定能运行通过，可能要自行修改一些代码才能运行通过。

软件截图

下面是部分截图，总共做了9个功能。
这里写图片描述

最基本的人脸检测，可以选择默认模型或者CNN模型，CNN模型运行耗时较长（在笔记本上跑挺慢的）。
这里写图片描述

换脸。
这里写图片描述

训练目标检测器，默认会导入我做好的猫数据集，也可以自行制作数据集。要使用到dlib的imglab工具，生成描述数据集信息的xml文件。自己训练相对也会比较花时间。
这里写图片描述
训练完成，会打印一些相关信息，后面控制台也会打印一些信息。
这里写图片描述
默认会导入我训练好的模型，这个是猫脸识别的模型。
这里写图片描述
下载链接

http://download.csdn.net/download/hongbin_xu/10226813
里面提供了两个下载链接。一个是python源码，一个是我打包好的exe可执行文件。
python源码，需要自行配置Python环境，安装dlib、opencv、pyqt等库；
软件使用python2编写，python3不保证一定能运行，需要自己调试或是修改部分代码；
exe文件，可以直接在Windows下运行，不需要安装依赖库；
目录说明

/app/下存放的是有关图像处理，后台功能实现的代码。
这里写图片描述

/gui/下存放的是有关GUI界面的文件，Ui开头的是在eric下编译生成的py文件，用来绘制GUI界面，没有Ui开头的是对应GUI界面交互的文件，定义了一些对应的槽函数来响应用户操作。
这里写图片描述

/images/文件夹下存放了一些测试图片。
/images/test_face_clustering/存放了测试人脸聚类功能时使用的一些图片。
/images/face_clustering_output/保存了人脸聚类的输出结果。
/images/test_face_exchange/存放了换脸功能的测试图片。
/images/test_object_detector/存放了训练数据集，在使用训练目标检测器功能时，会自动导入。里面放的是一些猫脸的数据集，默认会导入我用imglab（dlib提供的工具软件）做好的xml文件。
/images/test_shape_predictor/存放了训练数据集，用于训练人脸特征点检测器，软件默认会导入做好的xml文件，引入数据集。
剩下的几张图片，是随便放的一些测试图片。
这里写图片描述

/model/文件夹中放了一些官方提供的模型文件，程序中会用到。
这里写图片描述

/template/文件夹中存放了人脸比对功能中使用的模板图片，以及我生成好的模板。
这里写图片描述

在main.py中创建了主界面（定义在mainWindow.py中），mainWindow.py导入了其他所有的代码。
这里写图片描述
后记

这个软件也是断断续续地写的，哪天有多余时间就来写几个功能，也是当做练手用的小项目。用代码统计了一下有4000多行Python代码，不过除去用软件生成的画GUI界面的那些代码，差不多加起来也有2000-3000行吧。感觉主要时间都是花在调试bug上，写一个功能也花不了多少时间，也许自己还是太菜了。
最近一直在等我的双目摄像头，总算到了，正好也把软件给写完了，可以开始做实验了。