`JsonFileConsumerConfig<Pojo>` allow you to setup the `JsonFileConsumer<Pojo>`, the following code snippet shows how use that class to read a file and handling mutation:
```java
final StreamExecutionEnvironment env = StreamExecutionEnvironment.getExecutionEnvironment();
final JsonFileConsumerConfig<BusinessConfiguration> config = new JsonFileConsumerConfig<>(BusinessConfiguration.class)
        .setPath("s3://<YOUR_AWESOME_FILE>.json");
final JsonFileConsumer<BusinessConfiguration> consumer = new JsonFileConsumer<>(config);
env.setParallelism(parallelism);
consumer.getJsonFileStream(env)
        .addSink(...);
env.execute();
```
The file can be stored in all [Flink supported file systems](https://ci.apache.org/projects/flink/flink-docs-stable/ops/filesystems/#hdfs-and-hadoop-file-system-support) such as:
- [Amazon s3](https://aws.amazon.com/s3/)
- [Azure Blob Storage](https://docs.microsoft.com/en-us/azure/storage/)
- [Apache Hadoop HDFS](https://hadoop.apache.org/)

For a complete example, [JsonFileConsumerTest](https://github.com/fabricalab/streaming-flink-file-source/blob/master/src/test/java/it/fabricalab/JsonFileConsumerTest.java) contanins unit and integration test that explain how the library works.