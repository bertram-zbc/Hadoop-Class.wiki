##TriangleCount实验

以下图为例：

![有向图](http://7xszpw.com1.z0.glb.clouddn.com/10.png)

文件数据格式如下：

```
1 2
1 3
2 1
2 3
2 5
3 5
4 2
5 4
```
每一行表示一条有向边，数字表示顶点序号，中间以空格间隔。



###1.将有向边转换为无向边
 
   第一个MapReduce用于从文件读取两两点之间的边并处理掉重复边。

#####   Map：从文件读取一行数据，即两点的序号，key选择其中较小的，value选择其中较大的。

   ```
    /**
     * Mapper类实现，用于获取每条边
     */
    public static class GetEdgeMapper extends Mapper<LongWritable,Text,Text,Text>{

        Text outkey = new Text();
        Text outValue = new Text("");
        public void map(LongWritable key, Text value, Context context) throws IOException, InterruptedException {
            String []pointId = value.toString().split(" ");//获取两个点的序号
            int Id1 = Integer.parseInt(pointId[0]);//将字符串转为Int
            int Id2 = Integer.parseInt(pointId[1]);
            String edge=null;
            if(Id1 < Id2){//取其中较小的作为key
                edge=Id1+" "+Id2;
                outkey.set(edge);
                context.write(outkey,outValue);
            }else if(Id1 > Id2){
                edge=Id2+" "+Id1;
                outkey.set(edge);
                context.write(outkey,outValue);
            }
        }
    }
   ```
#####   Reduce:将重复的边删除，如上图，`边1->2`和`边2->1`经过Map得到的`<key-value>`都是`<1,2>`，出现重复，所以写入文件只写入一次。
   ```
    public static class GetEdgeReducer extends Reducer<Text,Text,Text,Text>{
        Text outvalue = new Text("");
        public void reduce(Text key, Iterable<Text> values, Context context) throws IOException, InterruptedException {
            context.write(key,outvalue);
        }
    }
   ```
   下图是第一次MapReduce得到的结果，其中`pagerank/output/temp1`是输出文件在当前HDFS文件系统的位置。
   
   ![中间文件一](http://7xszpw.com1.z0.glb.clouddn.com/2016-05-30 01-38-16屏幕截图.png)
   
   我们可以看出，这一步是将有向图转换为无向图：

   ![无向图](http://7xszpw.com1.z0.glb.clouddn.com/10.1.png)

   

第二个mapreduce报错

```
java.lang.Exception: java.lang.NumberFormatException: For input string: "26	"
	at org.apache.hadoop.mapred.LocalJobRunner$Job.runTasks(LocalJobRunner.java:462)
	at org.apache.hadoop.mapred.LocalJobRunner$Job.run(LocalJobRunner.java:529)
Caused by: java.lang.NumberFormatException: For input string: "26	"
	at java.lang.NumberFormatException.forInputString(NumberFormatException.java:65)
	at java.lang.Integer.parseInt(Integer.java:580)
	at java.lang.Integer.parseInt(Integer.java:615)
	at GraphBuilder.GraphBuilder$GraphBuilderReducer.reduce(GraphBuilder.java:48)
	at GraphBuilder.GraphBuilder$GraphBuilderReducer.reduce(GraphBuilder.java:41)
	at org.apache.hadoop.mapreduce.Reducer.run(Reducer.java:171)
	at org.apache.hadoop.mapred.ReduceTask.runNewReducer(ReduceTask.java:627)
	at org.apache.hadoop.mapred.ReduceTask.run(ReduceTask.java:389)
	at org.apache.hadoop.mapred.LocalJobRunner$Job$ReduceTaskRunnable.run(LocalJobRunner.java:319)
	at java.util.concurrent.Executors$RunnableAdapter.call(Executors.java:511)
	at java.util.concurrent.FutureTask.run(FutureTask.java:266)
	at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1142)
	at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:617)
	at java.lang.Thread.run(Thread.java:745)
16/05/29 22:31:06 INFO mapreduce.Job: Job job_local488634971_0002 running in uber mode : false
16/05/29 22:31:06 INFO mapreduce.Job:  map 100% reduce 0%
16/05/29 22:31:06 INFO mapreduce.Job: Job job_local488634971_0002 failed with state FAILED due to: NA
16/05/29 22:31:06 INFO mapreduce.Job: Counters: 35
```
原因：reduce写入文件时会在key和value之间自动加入`\t`，第一个value设置为`""`，但是最后还是有"\t"，由于这个的存在导致了String转Int时报错。