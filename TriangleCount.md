##TriangleCount实验

1. 第一个MapReduce用于从文件读取两两点之间的边并处理掉重复边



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