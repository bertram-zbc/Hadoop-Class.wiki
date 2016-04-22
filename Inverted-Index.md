###实验中的问题
 
1. hadoop有点坑啊，不同的包中有很多相同名字的方法，很容易导错包。

比如Context在`org.apache.hadoop.mapreduce.Mapper`和`org.apache.hadoop.mapreduce.Reducer`都有，但是包含的方法不同。我在mapper中需要调用getInputSplit()方法，但不幸的是导入的是Reducer的包，所以找了挺久才发现是导包的问题。