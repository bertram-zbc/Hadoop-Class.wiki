## Hadoop-2.7.1安装配置

因为服务器hadoop版本升级，之前配置的hadoop-0.20.205已无法运行，所以重新配置Hadoop-2.7.1版本。

详细配置过程参考[官方文档](http://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-common/SingleCluster.html)。

### 下载hadoop-2.7.1

1. 解压并打开`/etc/hadoop/hadoop-env.sh`,添加

   `export JAVA_HOME=/usr/java/jdk1.8.0_77`

   这里的JAVA_HOME设置为自己的java路径。

2. 修改配置文件`etc/hadoop/core-site.xml`和`etc/hadoop/hdfs-site.xml`

   etc/hadoop/core-site.xml:

   ```
   <configuration>
      <property>
          <name>hadoop.tmp.dir</name>
          <value>file:/home/hadoop/hadoop_installs/hadoop-2.7.1/tmp</value>
          <description>Abase for other temporary directories.</description>
      </property>
      <property>
          <name>fs.defaultFS</name>
          <value>hdfs://localhost:9000</value>
      </property>
   </configuration>
   ```
   etc/hadoop/hdfs-site.xml：

   ```
   <configuration>
      <property>
          <name>dfs.replication</name>
          <value>1</value>
      </property>
      <property>
          <name>dfs.namenode.name.dir</name>
          <value>file:/home/hadoop/hadoop_installs/hadoop-2.7.1/dfs/name</value>
      </property>
      <property>
          <name>dfs.datanode.data.dir</name>
          <value>file:/home/hadoop/hadoop_installs/hadoop-2.7.1/dfs/data</value>
      </property>
   </configuration>
   ```
3. 格式化节点

   `hdfs namenode -format`

4. 启动hadoop

   `start-dfs.sh`

   当出现6个进程，表示配置成功

   >

   >

   >

   >
   
   >

   >

   