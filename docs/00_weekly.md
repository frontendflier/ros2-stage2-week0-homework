# Week 0

这周主要重新把ROS2环境捡了起来，然后开始接触SLAM相关内容。

虽然之前配过Ubuntu虚拟机，但已经有半年左右没碰了，所以先重新熟悉了一下终端和基础linux语言，也顺便确认了ROS2 Humble环境没有问题。

ROS2基础部分重新做了一遍talker/listener实验。这次仔细看了看topic里面到底在传什么数据，试图理解publisher和subscriber为什么要这样设计。

之后学习了TF2。

这一部分刚开始其实挺困惑的，因为一直不明白机器人为什么需要这么多frame。后来在rviz里面反复看了几遍，又查了一些资料，慢慢理解了base_link、laser、odom、map之间的关系。现在的理解是：TF本质上是在帮机器人维护不同坐标系之间的位置关系，不然各个传感器的数据根本没办法对应到一起啊，对吧。

后面开始接触SLAM Toolbox（按照微信群里要求）。

最开始看到scan、map、pose这些词的时候有点懵，貌似听过，但不知道它们之间是啥关系。

现在懂啦，SLAM Toolbox做的事情大概是：收到激光雷达的scan数据 → 根据上一时刻的位置猜测机器人在哪里 → 通过scan matching比较前后两次扫描 → 得到新的pose → 更新map→然后再根据map优化一下pose，最后等待下一个scan。
而且他是同时做定位和建图的！！！走一步就更新一次地图，实时更新，地图一点点长出来。不是最后才生成一个地图的。

然后我问啊，我说scan matching咋得出的pose呢。我简单讲就是：机器人拿着两次扫描结果，拼命想办法让它们尽量重合（“我要怎么平移和旋转，才能让这两组点，重合度最高？”），从而反推出自己刚刚移动了多少。

我又问：为啥这个要存在，控制轮子的节点不知道自己走的运动轨迹？嗷，因为控制轮子的节点和SLAM节点虽然是两个不同节点（会通过topic疯狂沟通，很快很准确），然而，轮子可能骗人，比方说如果地面打滑，那么轮子转几圈无法推导实际走了多少。虽然但是，Wheel Encoder也不是没用，我看了下，它仍然是三个参考项之一。

就学了这些。继续努力。


下面是week0 共同作业的截图（SLAM的我发群里了）
<img width="865" height="771" alt="image" src="https://github.com/user-attachments/assets/dba53354-8f75-48de-b6fd-461f9fea1f36" />
<img width="1161" height="1023" alt="image" src="https://github.com/user-attachments/assets/3c2576b6-151f-4610-a29a-5912948bdc2b" />
<img width="744" height="684" alt="image" src="https://github.com/user-attachments/assets/bb78bf14-62e9-40a3-99bd-882cee524888" />
<img width="727" height="645" alt="image" src="https://github.com/user-attachments/assets/d8a2015f-7c2e-43f9-a0ab-f78baebeeee3" />




