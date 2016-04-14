##Hadoop安装配置实验报告

姓名:周博聪  学号:131220024  邮箱:804027870@qq.com

###实验目的
搭建Hadoop伪分布集群环境，掌握Hadoop集群的基本使用方法并运行WordCount词频统计。

###实验步骤
####1. 创建用户

为Hadoop创建一个专门的用户组，然后在该用户组下创建Hadoop用户

`group add hadoop-user`

`useradd -g hadoop_user -d /home/hadoop hadoop`

`hadoop [给用户hadoop设置口令]`

####2. 下载安装JDK
将JDK安装在`root/usr/java`目录下

JDK：http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

####3. 下载安装Hadoop

为确保本机Hadoop环境与服务器集群Hadoop环境版本相同，这里选择安装Hadoop-0.20.205。
Hadoop的所有官方发布版，点击[下载](https://archive.apache.org/dist/hadoop/core/)。

Hadoop-0.20.205：https://archive.apache.org/dist/hadoop/core/hadoop-0.20.205.0/
* 从Hadoop官网下载hadoop安装包
* 建立安装目录

`mkdir ~/hadoop_installs`
* 把hadoop-0.20.205.0.tar.gz放到安装目录下，并解压

`tar -zxvf hadoop-0.20.205.0.tar.gz`


####4. 配置SSH

