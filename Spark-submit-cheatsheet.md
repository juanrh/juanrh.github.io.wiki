## Using a local interpreter 
local interpreter following https://spark.apache.org/docs/latest/programming-guide.html

```bash
spark-shell --master local[4]
```

## Using yarn
From a HDP 2.1 sandbox
```bash
export YARN_CONF_DIR=/etc/hadoop/conf
spark-submit --class <your packages>.<your main class> --master yarn-cluster  --num-executors 3  --driver-memory 650m  --executor-memory 750m  --executor-cores 2 <your jar> [main class args]
```

In a sandbox use `rm -rf /hadoop/yarn/local/usercache/root/filecache/*` before submit to clean up temp files. 


If using pipe, that implies off heap memory for the subprocess and communitacion, or other thing that uses memory outside the heap as pointed at https://spark.apache.org/docs/latest/running-on-yarn.html, use  --conf "spark.yarn.executor.memoryOverhead=xxxx", e.g. 

```bash
spark-submit --class <your packages>.<your main class> --master yarn-cluster  --num-executors 3  --driver-memory 650m  --executor-memory 750m  --conf "spark.yarn.executor.memoryOverhead=650m" --executor-cores 2  <your jar> [main class args]
```

This has changed in Spark 1.3 from an absolute value to a proportion, TODO 
