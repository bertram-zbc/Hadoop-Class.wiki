###Hbase&Hive安装使用

* Hbase安装

* Hive安装

从Hive官网下载最新版本Hive2.0，因为Hadoop安装的是2.7的版本。注意版本支持的问题，具体参考下载页。

解压

`$ tar -xzvf hive-x.y.z.tar.gz`

设置环境变量

`$ gedit ~/.bashrc`

在最后加入

`export HIVE_HOME={{pwd}}`

`export PATH=$HIVE_HOME/bin:$PATH`

####注意配置完成后不要直接运行Hive，否则会报错：

`Logging initialized using configuration in jar:file:/home/hadoop/hive/apache-hive-2.0.0-bin/lib/hive-common-2.0.0.jar!/hive-log4j2.properties
Exception in thread "main" java.lang.RuntimeException: Hive metastore database is not initialized. Please use schematool (e.g. ./schematool -initSchema -dbType ...) to create the schema. If needed, don't forget to include the option to auto-create the underlying database in your JDBC connection string (e.g. ?createDatabaseIfNotExist=true for mysql)`

如果你想知道具体原因，请点击[这里](http://stackoverflow.com/questions/35655306/hive-installation-issues-hive-metastore-database-is-not-initialized)

在第一次运行前，输入

`$ schematool -initSchema -dbType derby`

如果已经运行且报错

`$ mv metastore_db metastore_db.tmp`

`$ schematool -initSchema -dbType derby`

重新运行