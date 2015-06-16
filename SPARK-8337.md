See issue [here](https://issues.apache.org/jira/browse/SPARK-8337), and original thread [here](http://apache-spark-developers-list.1001551.n3.nabble.com/Re-Spark-1-4-Python-API-for-getting-Kafka-offsets-in-direct-mode-tt12714.html)

## Building and testing pyspark kafka utils
First [compile spark](https://github.com/juanrh/devops/wiki/Compiling-and-developing-with-the-Spark-source). 
PySpark tests are runned from `git/spark/python` with `./run-tests`. 

For development remember to add Py4J to the python path, a copy is in `git/spark/python/lib/py4j-0.8.2.1-src.zip`. The following code worked for Spark 1.2.1, even in windows

```python
_spark_root = "C:/Users/bc24u_000/Sistemas/Spark/spark-1.2.1-bin-hadoop2.4"
import sys, os
sys.path.append(os.path.join(_spark_root, "python"))
sys.path.append(os.path.join(_spark_root, "python", "lib", "py4j-0.8.2.1-src.zip"))
os.environ["SPARK_HOME"] = _spark_root 
'''
Following Python version of "Self-Contained Applications" from http://spark.apache.org/docs/latest/quick-start.html
'''
 
from pyspark import SparkContext
sc = SparkContext("local[5]", "Hello Spark")
...
```

### Modifying the pyspark source
For example 
1. edit 

## TODOs
* If an adaptation of [the trick of casting to HasOffsetRanges](https://spark.apache.org/docs/latest/streaming-kafka-integration.html#tab_scala_2) could be a first quick solution, but [the original thread](http://apache-spark-developers-list.1001551.n3.nabble.com/Re-Spark-1-4-Python-API-for-getting-Kafka-offsets-in-direct-mode-tt12714.html) suggests that is not so easy in Python, investigate a bit. We could use [this example](https://github.com/juanrh/data42/blob/master/spark13_playground/src/main/scala/com/github/juanrh/spark_kafka/KafkaDirectGetOffsetExample.scala) in Scala as a guide. Note `KafkaUtilsPythonHelper` is defined in `git/spark/python/external/kafka/src/main/scala/org/apache/spark/streaming/kafka/KafkaUtils.scala` and defines `def createOffsetRange`, which is used from `class OffsetRange(object)` at `git/spark/python/pyspark/streaming/kafka.py`. So it looks like that should work ok. 

If this works notify to both the issue and the mailing list

* If that doesn't work, and maybe even if it does, an extra method should be added to the class `KafkaUtils` at `git/spark/python/pyspark/streaming/kafka.py`. For now all we have is:

```python
@staticmethod
def createDirectStream(ssc, topics, kafkaParams, fromOffsets={},
                       keyDecoder=utf8_decoder, valueDecoder=utf8_decoder)
```

which is based on 
```python
 helperClass = ssc._jvm.java.lang.Thread.currentThread().getContextClassLoader() \
                .loadClass("org.apache.spark.streaming.kafka.KafkaUtilsPythonHelper")
 helper = helperClass.newInstance()

 jfromOffsets = dict([(k._jTopicAndPartition(helper), v) for (k, v) in fromOffsets.items()])
 jstream = helper.createDirectStream(ssc._jssc, kafkaParams, set(topics), jfromOffsets)
```
where `KafkaUtilsPythonHelper` is defined in `git/spark/python/external/kafka/src/main/scala/org/apache/spark/streaming/kafka/KafkaUtils.scala` and defines `createDirectStream` as

```scala
def createDirectStream(
      jssc: JavaStreamingContext,
      kafkaParams: JMap[String, String],
      topics: JSet[String],
      fromOffsets: JMap[TopicAndPartition, JLong]
    ): JavaPairInputDStream[Array[Byte], Array[Byte]] = {

    if (!fromOffsets.isEmpty) {
      import scala.collection.JavaConversions._
      val topicsFromOffsets = fromOffsets.keySet().map(_.topic)
      if (topicsFromOffsets != topics.toSet) {
        throw new IllegalStateException(s"The specified topics: ${topics.toSet.mkString(" ")} " +
          s"do not equal to the topic from offsets: ${topicsFromOffsets.mkString(" ")}")
      }
    }

    if (fromOffsets.isEmpty) {
      KafkaUtils.createDirectStream[Array[Byte], Array[Byte], DefaultDecoder, DefaultDecoder](
        jssc,
        classOf[Array[Byte]],
        classOf[Array[Byte]],
        classOf[DefaultDecoder],
        classOf[DefaultDecoder],
        kafkaParams,
        topics)
    } else {
      val messageHandler = new JFunction[MessageAndMetadata[Array[Byte], Array[Byte]],
        (Array[Byte], Array[Byte])] {
        def call(t1: MessageAndMetadata[Array[Byte], Array[Byte]]): (Array[Byte], Array[Byte]) =
          (t1.key(), t1.message())
      }

      val jstream = KafkaUtils.createDirectStream[
        Array[Byte],
        Array[Byte],
        DefaultDecoder,
        DefaultDecoder,
        (Array[Byte], Array[Byte])](
          jssc,
          classOf[Array[Byte]],
          classOf[Array[Byte]],
          classOf[DefaultDecoder],
          classOf[DefaultDecoder],
          classOf[(Array[Byte], Array[Byte])],
          kafkaParams,
          fromOffsets,
          messageHandler)
      new JavaPairInputDStream(jstream.inputDStream)
    }
  }
...


```

What is missing are two of the methods related to Kafka direct API from `git/spark/python/external/kafka/src/main/scala/org/apache/spark/streaming/kafka/KafkaUtils.scala`. Although only 2 methods appear in [the documentation](http://spark.apache.org/docs/latest/api/scala/index.html#org.apache.spark.streaming.kafka.KafkaUtils$) we have 3 methods in the code

```scala
def createDirectStream[
    K: ClassTag,
    V: ClassTag,
    KD <: Decoder[K]: ClassTag,
    VD <: Decoder[V]: ClassTag,
    R: ClassTag] (
      ssc: StreamingContext,
      kafkaParams: Map[String, String],
      fromOffsets: Map[TopicAndPartition, Long],
      messageHandler: MessageAndMetadata[K, V] => R
  ): InputDStream[R] 

def createDirectStream[
    K: ClassTag,
    V: ClassTag,
    KD <: Decoder[K]: ClassTag,
    VD <: Decoder[V]: ClassTag,
    R: ClassTag] (
      ssc: StreamingContext,
      kafkaParams: Map[String, String],
      topics: Set[String],
      messageHandler: MessageAndMetadata[K, V] => R
  ): InputDStream[R]

def createDirectStream[
    K: ClassTag,
    V: ClassTag,
    KD <: Decoder[K]: ClassTag,
    VD <: Decoder[V]: ClassTag] (
      ssc: StreamingContext,
      kafkaParams: Map[String, String],
      topics: Set[String]
  ): InputDStream[(K, V)] 
```

Note the second one looks the same as the new intermediate method proposed in [SPARK-6714](https://github.com/apache/spark/pull/5367)

```scala
def createDirectStream[
    K: ClassTag,
    V: ClassTag,
    KD <: Decoder[K]: ClassTag,
    VD <: Decoder[V]: ClassTag,
    R: ClassTag] (
      ssc: StreamingContext,
      kafkaParams: Map[String, String],
      topics: Set[String],
      messageHandler: MessageAndMetadata[K, V] => R
  ): InputDStream[R]
```

We could use [this example](https://github.com/juanrh/data42/blob/master/spark13_playground/src/main/scala/com/github/juanrh/spark_kafka/KafkaDirectGetOffsetPreciseExample.scala) in Scala to test this. 