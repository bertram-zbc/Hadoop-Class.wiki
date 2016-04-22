###实验中的问题
 
1. hadoop有点坑啊，不同的包中有很多相同名字的方法，很容易导错包。

比如Context在`org.apache.hadoop.mapreduce.Mapper`和`org.apache.hadoop.mapreduce.Reducer`都有，但是包含的方法不同。我在mapper中需要调用getInputSplit()方法，但不幸的是导入的是Reducer的包，所以找了挺久才发现是导包的问题。

2. key的问题

java.lang.ClassCastException: org.apache.hadoop.io.LongWritable cannot be cast to org.apache.hadoop.io.Text
        at inverted_index.InvertIndexMapper.map(InvertIndexMapper.java:14)
        at org.apache.hadoop.mapreduce.Mapper.run(Mapper.java:144)
        at org.apache.hadoop.mapred.MapTask.runNewMapper(MapTask.java:764)
        at org.apache.hadoop.mapred.MapTask.run(MapTask.java:370)
        at org.apache.hadoop.mapred.LocalJobRunner$Job.run(LocalJobRunner.java:212)

貌似是在重写map函数的时候将key的类型直接定义为Text就会报错，（但是讲义上就是这么写的啊Orz）。

然后我把key的类型改成Object了。
