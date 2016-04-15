##Hadoop安装配置实验报告

姓名:周博聪  学号:131220024  邮箱:804027870@qq.com

###实验环境
Ubuntu 15.10, Java1.8.0_77, Hadoop-0.20.205

###实验目的
搭建Hadoop伪分布集群环境，掌握Hadoop集群的基本使用方法并运行WordCount词频统计。

###实验步骤
####1. 创建用户

为Hadoop创建一个专门的用户组，然后在该用户组下创建Hadoop用户

`groupadd hadoop-user`

`useradd -g hadoop-user -d /home/hadoop hadoop`

`passwd hadoop [给用户hadoop设置口令]`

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


####4. 免密码SSH访问配置

hadoop的进程之间同信使用ssh方式，需要每次都要输入密码。为了实现自动化操作，需要配置ssh免密码登陆方式。方式是创建一个认证文件,然后用public key实现免密码的登录连接。过程如下:

* 执行命令产生认证文件

   `ssh-keygen -t rsa -P ''`

* 将该文件复制到名为authorized_keys的文件

   `cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys`

* 测试一下看看能不能登入

   `ssh localhost`

####5. 配置环境变量

* 编辑～/.bashrc文件

   `vi ~/.bashrc`

* 设置如下环境变量
 
   `PATH=$PATH:$HOME/bin`

   `export JAVA_HOME=/usr/java/jdk1.8.0_77`

   `export HADOOP_HOME=/home/hadoop/hadoop_installs/hadoop-0.20.205.0`

   `export HADOOP_HOME_WARN_SUPPRESS=1`

   `export PATH=$PATH:$JAVA_HOME/bin:$HADOOP_HOME/bin`

   `export CLASSPATH=$JAVA_HOME/lib:.`

   注意在更改完成后需要输入命令`source ~/.bashrc`使设置生效。

####6. 修改Hadoop配置文件

* 在conf/hadoop-env.sh文件中增加：
 
   `# The java implementation to use.  Required.`
    
   `export JAVA_HOME=/usr/java/jdk1.8.0_77`

* 在conf/core-site.xml文件中增加：
 
         <property>

                <name>fs.default.name</name>

                <value>hdfs://localhost:9000</value>

         </property>

   fs.default.name - 这是一个描述集群中NameNode结点的URI(包括协议、主机名称、端口号)，集群里面的每一台机器都需要知道NameNode的地
   址。DataNode结点会先在NameNode上注册，这样它们的数据才可以被使用。独立的客户端程序通过这个URI跟DataNode交互，以取得文件的块列
   表。
	
         <property>

                <name>hadoop.tmp.dir</name>

                <value>/home/hadoop/tmp</value>

         </property>

   hadoop.tmp.dir - 是hadoop文件系统依赖的基础配置，很多路径都依赖它。

* 在conf/hdfs-site.xml中增加如下内容

         <property>
		
                <name>dfs.replication</name>
		
                <value>1</value>

         </property>
	
   dfs.replication - 它决定着系统里面的文件块的数据备份个数。对于一个实际的应用，它应该被设为3（这个数字并没有上限，但更多的备份可
   能并没有作用，而且会占用更多的空间）。少于三个的备份，可能会影响到数据的可靠性(系统故障时，也许会造成数据丢失)。

         <property>

                <name>dfs.name.dir</name>
		
                <value>/home/hadoop/hdfs/name</value>
	
         </property>

   dfs.data.dir - 这是DataNode结点被指定要存储数据的本地文件系统路径。
 
         <property>
		
                <name>dfs.data.dir</name>
		
                <value>/home/hadoop/hdfs/data</value>
	
         </property>

   dfs.name.dir - 这是NameNode结点存储hadoop文件系统信息的本地系统路径。这个值只对NameNode有效，DataNode并不需要使用到它。上面对
   于/temp类型的警告，同样也适用于这里。在实际应用中，它最好被覆盖掉。

* 在conf/mapred-site.xml中增加如下内容

         <property>
		
                <name>mapred.job.tracker</name>
		
                <value>localhost:9001</value>
	
         </property>

   mapred.job.tracker - JobTracker的主机（或者IP）和端口。


####7. 格式化namenode

`hadoop namenode -format`

当出现"......has been successfully format"说明格式化成功。


####8. 启动HDFS和MapReduce

* 执行以下命令启动：

   `start-all.sh`

* 用JPS命令检查是否正常启动

   `jps`

   如果显示以下所有进程信息则说明启动成功

   > 2529 SecondaryNameNode

   >2771 TaskTracker

   >11828 Jps

   >2617 JobTracker

   >2171 NameNode

   >2380 DataNode

####9. 停止HDFS和MapReduce

   `stop-all.sh`

####10. 运行

* 在Linux文件系统下（如～/test）创建三个文本数据文件

   > test1.txt（下载地址：http://www.chinadaily.com.cn/china/2016-04/14/content_24553017.htm）

   > test2.txt（下载地址：http://www.chinadaily.com.cn/business/2016-04/14/content_24539854.htm） 

   > test3.txt（下载地址：http://www.chinadaily.com.cn/culture/2016-04/14/content_24539022.htm） 

* 在HDFS中创建input文件夹

   `hadoop dfs -mkdir input`

* 将文件复制到HDFS文件系统中

   `hadoop dfs -copyFromLocal ~/test/* input`

* 进入hadoop工程目录并运行

   `hadoop jar hadoop-example-0.20.205.0.jar wordcount input output`

   output是输出结果的文件，注意output文件夹是不能存在的，hadoop会自动创建。如果存在，可以使用`hadoop dfs -rmr output`删除。

####11. 运行结果

* Hadoop Web作业状态查看作业运行状态：

   ![](http://7xszpw.com2.z0.glb.clouddn.com/2016-04-14 23-27-58屏幕截图.png)

* 查看实验输出

   ![](http://7xszpw.com2.z0.glb.clouddn.com/2016-04-14 23-27-35屏幕截图.png)

* 查看分词结果

   `hadoop dfs -cat output/*`

   ![](http://7xszpw.com2.z0.glb.clouddn.com/2016-04-14 23-55-56屏幕截图.png)

####11. 实验体会

总的来说，配置环境这种事主要就是细心吧，难度到不是很大，但容易遇到些奇怪的问题。我碰到的问题大概有ssh配置时命令打错导致没有生成公私钥，还有就是没有source环境配置文件导致后来出了些奇怪的问题。

