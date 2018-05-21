# 课程目标：
通过本课程，首先我们会学到一些诸如：颜色、色彩空间等物理概念知识，然后我们会学习颜色传感器的基本原理、使用方法和应用场景以及在机器人领域的颜色传感器是如何被使用的。最后，我们要通过一个Yanshee过红绿灯的实验课来增强大家对颜色传感器的实际应用能力。

# 课程引入原因：
生活是五彩斑斓的，我们的生活在一个多彩的世界里，但是是什么让我们能分辨颜色的呢？原来我们的眼睛里视网膜上有一种叫做视锥细胞的东西，视锥细胞除感强光外，还有色觉及形觉的功能。根据三原色学说，正常色觉者，视锥细胞外节含有三种不同感光色素(红、绿、蓝)，各吸收一定的波长光线而产生色觉。对其它波长光线也可重叠吸收，故可产生各种色觉。所以人的眼睛就能辨出各种不同的色彩。然而我们想让机器人产生颜色的概念于是就有了颜色传感器的诞生。也许有了它，机器人就可以很轻松的识别出一盆绿色的花或者一片蓝色的天空。

# 基础概念及知识点介绍：

## 颜色：
颜色是通过眼、脑和我们的生活经验所产生的对光的视觉感受，我们肉眼所见到的光线，是由波长范围很窄的电磁波产生的，不同波长的电磁波表现为不同的颜色，对色彩的辨认是肉眼受到电磁波辐射能刺激后所引起的视觉神经感觉。

## RGB色彩空间：
RGB颜色空间以R(Red红)、G(Green绿)、B(Blue蓝)三种基本色为基础，进行不同程度的叠加，产生丰富而广泛的颜色，所以俗称三基色模式。在大自然中有无穷多种不同的颜色，而人眼只能分辨有限种不同的颜色，RGB模式可表示一千六百多万种不同的颜色，在人眼看来它非常接近大自然的颜色，故又称为自然色彩模式。红绿蓝代表可见光谱中的三种基本颜色或称为三原色，每一种颜色按其亮度的不同分为256个等级。

## HSV色彩空间：
HSV (色相hue,饱和度saturation, 明度value), 也称HSB (B指brightness) 是艺术家们常用的，因为与加法减法混色的术语相比，使用色相，饱和度等概念描述色彩更自然直观。HSV是RGB色彩空间的一种变形，它的内容与色彩尺度与其出处——RGB色彩空间有密切联系。

## 人眼睛分辨颜色原理：
目前多数人接受的是托马斯-杨等提出的视觉的三原色学说。在视网膜中存在分别对红，绿，蓝光线特别敏感的三种视锥细胞或相应的三种感光色素，当光谱上波长介于这三者之间的光线作用于视网膜时，这些光线可以对敏感波长与之相近的两种视锥细胞或感光色素起不同程度的刺激作用，在中枢神经系统引起介于这两种原色之间的其他颜色感觉。

我们看东西其实就是用眼睛接收可见光。可见光是电磁波的一个频段。我们把感受到的不同频率的电磁波映射成不同的颜色。遇到过高或过低频率的电磁波（红外线等等）眼睛处理不了，所以就看不见。所以，颜色只是人的主观感受，不是物体的客观属性。物体只是在发射或反射电磁波。

![](https://github.com/UBTEDU/YanShee-Curriculum/blob/master/img/project9/%E5%85%89%E8%B0%B1%E5%9B%BE.png)

# 环境准备：

## 硬件需求：
Yanshee机器人一台、颜色传感器一个

## 软件需求：
树莓派Rasbian系统、python环境

## 实物图：
颜色传感器：

## 硬件连接图：
![](https://github.com/UBTEDU/YanShee-Curriculum/blob/master/img/project9/%E9%A2%9C%E8%89%B2%E4%BC%A0%E6%84%9F%E5%99%A8%E8%BF%9E%E6%8E%A5%E5%9B%BE.png)

# 工作原理：
颜色传感器，利用色敏元器件将光信号转换为电流转换，再进行微小电流信号预处理，再进行A/D转换，最后将数字信号交予单片机或微机处理，最后输出特定的RGB值，通过比色卡对比，输出颜色值。Yanshee机器人通过颜色传感器读出颜色值，做相应的动作和场景互动等。

## 原理框图：
![](https://github.com/UBTEDU/YanShee-Curriculum/blob/master/img/project9/MCU.PNG)

# Yanshee机器人身上的颜色传感器安装图
![](https://github.com/UBTEDU/YanShee-Curriculum/blob/master/img/project9/%E9%A2%9C%E8%89%B2%E4%BC%A0%E6%84%9F%E5%99%A8%E5%AE%89%E8%A3%85%E5%9B%BE.png)

# 举例：通过python编程实现颜色传感器应用场景体验
基础实验：基本数据读取，我们通过Yanshee SDK API进行python代码编程。然后执行相关代码：

```
#!/usr/bin/python
# _*_ coding: utf-8 -*-

importtime
importRobotApi

RobotApi.ubtRobotInitialize()
#------------------------------Connect----------------------------------
gIPAddr=""
robotinfo=RobotApi.UBTEDU_ROBOTINFO_T()
#The robot name you want to connect
robotinfo.acName="Yanshee_0A7E"
ret=RobotApi.ubtRobotDiscovery("SDK", 15, robotinfo)
if (0!= ret):
print ("Return value: %d"% ret)
exit(1)

gIPAddr=robotinfo.acIPAddr
ret=RobotApi.ubtRobotConnect("SDK", "1", gIPAddr)
if (0!= ret):
print ("Can not connect to robot %s"%robotinfo.acName)
exit(1)

#---------------------------Read Sensor Value---------------------------

color_sensor=RobotApi.UBTEDU_ROBOTCOLOR_SENSOR_T()
whileTrue:
time.sleep(2)
ret=RobotApi.ubtReadSensorValue("color",touch_sensor,16)
if ret !=0:
print("Can not read Sensor value. Error code: %d"% (ret))  
else:
print("Read Color Sensor RedValue: %d "% (color_sensor.iRedValue))
		print("Read Color Sensor GreenValue: %d "% (color_sensor.iGreenValue))
		print("Read Color Sensor BlueValue: %d "% (color_sensor.iBlueValue))

#---------------------------Disconnect----------------------------------
RobotApi.ubtRobotDisconnect("SDK","1",gIPAddr)
RobotApi.ubtRobotDeinitialize()
```

## 高级实验：会过红绿灯的Yanshee
Yanshee机器人在模拟红绿灯环境下，先看到红灯后停止前进并蹲下休息，看到绿灯后起立并走过马路。语音播报：“成功通过红绿灯”

# 应用场景：
工业机器人，通过颜色来区分物件，完成生产作业。消费级领域机器人通过颜色来分辨小球进行分拣和示范教育等等。总之，它的用途非常广泛。

# 拓展阅读：
后续有了颜色传感器我们就可以通过它获得机器人对颜色的感知来编写出各式各样有趣的场景了。它就像是机器人的眼睛触觉，让机器人变的更加聪明
