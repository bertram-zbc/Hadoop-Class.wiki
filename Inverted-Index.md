### 实验中的问题
 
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

## Mapper抽象类是一个泛型，有4个形式的参数类型，分别指定map函数的输入键，输入值，输出键，输出值。输入键没有用到（实际代表行在文本中格的位置，没有这方面的需要，所以忽略），输入值是一样文本，输出键为单词，输出值代表单词出现的次数。

3. key的作用

key用来记录每个单词的偏移，方便区分在文档中不同位置出现同一个词。但是有一个问题需要注意，就是map是默认调用LineRecordReader方法以行为单位读取的，所以当一行中出现两个相同的单词时，对应的value是相同的。

然后我把key的类型改成Object了。

### 还需要了解下mapper和reducer的参数`Mapper<Object,Text,Text,IntWritable>`貌似和输出格式有关
