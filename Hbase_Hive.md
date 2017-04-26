## Hbase&Hive配置

### 1. Hbase配置

### 2. Hive配置

从Hive官网下载最新版本Hive2.0，因为Hadoop安装的是2.7的版本。注意版本支持的问题，具体参考下载页。

解压

`$ tar -xzvf hive-x.y.z.tar.gz`

设置环境变量

`$ gedit ~/.bashrc`

在最后加入

`export HIVE_HOME={{pwd}}`

`export PATH=$HIVE_HOME/bin:$PATH`

#### 注意配置完成后不要直接运行Hive，否则会报错：

```
Logging initialized using configuration in jar:file:/home/hadoop/hive/apache-hive-2.0.0-bin/lib/hive-common-2.0.0.jar!/hive-log4j2.properties
Exception in thread "main" java.lang.RuntimeException: Hive metastore database is not initialized. Please use schematool (e.g. ./schematool -initSchema -dbType ...) to create the schema. If needed, don't forget to include the option to auto-create the underlying database in your JDBC connection string (e.g. ?createDatabaseIfNotExist=true for mysql)
```

如果你想知道具体原因，请点击[这里](http://stackoverflow.com/questions/35655306/hive-installation-issues-hive-metastore-database-is-not-initialized)

在第一次运行前，输入

`$ schematool -initSchema -dbType derby`

如果已经运行且报错

`$ mv metastore_db metastore_db.tmp`

`$ schematool -initSchema -dbType derby`

重新运行

`$ hive`

### 3. HBase Shell使用

启动hadoop和hbase

`$ start-all.sh`

`$ start-hbase.sh`

进入hbase 的命令行Shell

`$ hbase shell`

1. 创建表

`> create 'test','cf'`

创建一个名为test的表，有一个列族cf。

2. 插入数据

`> put 'test','row1','cf:a','value1'`

`> put 'test','row2','cf:b','value2'`

`> put 'test','row3','cf:c','value3'`

`> put 'test','row1','cf:c','value4'`

3. 读出数据

`> scan 'test'`

ROW                   COLUMN+CELL                                               
 row1                 column=cf:a, timestamp=1463039296930, value=value1        
 row1                 column=cf:c, timestamp=1463039336324, value=value4        
 row2                 column=cf:b, timestamp=1463039318366, value=value2        
 row3                 column=cf:c, timestamp=1463039328998, value=value3        
3 row(s) in 0.1080 seconds

4. 删除表

HBase删除表必须先把表下线，才能删除

`> disable 'test'`

删除表

`> drop 'test'`

使用list可以查看HBase中的所有表，可以发现test已经被删除

`> list`

* HBase编程API接口

HBase类

```
package test;

import org.apache.hadoop.conf.Configuration;

import org.apache.hadoop.hbase.HBaseConfiguration;

import org.apache.hadoop.hbase.HColumnDescriptor;
import org.apache.hadoop.hbase.HTableDescriptor;
import org.apache.hadoop.hbase.TableName;
import org.apache.hadoop.hbase.client.*;
import org.apache.hadoop.hbase.util.Bytes;

import java.io.IOException;

/**
 * @author Bertram 
 *
 */
public class HbaseTest {
    //HBase的配置设置
    private static Configuration config = null;
    private static Connection connection = null;
    static {
        config = HBaseConfiguration.create();
        try {
            connection = ConnectionFactory.createConnection(config);
        } catch (IOException e) {
            e.printStackTrace();
        }
        config.set("hbase.zookeeper.quorum", "127.0.0.1");
        config.set("hbase.zookeeper.property.clientPort", "2181");
    }
    //一系列操作.....
}
```

创建表

```
    //创建表操作

    public void createTable() {

        Admin admin = null;

        try {
            admin = connection.getAdmin();

            String tableName = "test";

            if (!admin.isTableAvailable(TableName.valueOf(tableName))) {
                HTableDescriptor hbaseTable = new HTableDescriptor(TableName.valueOf(tableName));
                hbaseTable.addFamily(new HColumnDescriptor("family1"));
                hbaseTable.addFamily(new HColumnDescriptor("family2"));
                admin.createTable(hbaseTable);
            }
        } catch (Exception e) {
            e.printStackTrace();
        } finally {
            try {
                if (admin != null) {
                    admin.close();
                }
            } catch (Exception e2) {
                e2.printStackTrace();
            }
        }
    }
```

### 4. HBase编程实例：文本倒排索引的HBase储存


### 5. Hive使用

实现`ExportHBase`，将上述在habse中的表‘Wuxia’导出，具体可参考`HBase&Hive/export/ExportHBase.java`，具体就是扫描Hbase并写入文件。

将导出的文件`AllResult.txt`导入Hive

```
hive> create table Wuxia(word string,count double) row format delimited fields terminated by '\t' stored as textfile;

hive> load data local inpath '/home/hadoop/桌面/AllResult.txt' into table Wuxia;
```
利用Sql语句可以进行查询等操作

`hive> select * from Wuxia where count > 300`
