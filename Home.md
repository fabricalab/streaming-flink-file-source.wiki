## Configure the *Source Operator*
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

Via `JsonFileConsumerConfig` it's possible to configure the following properties, foreach is defined a default value:  

| Name | Description | Default Value |
|---|---|---|
| operatorName  | the name displayed in the [execution plan](https://ci.apache.org/projects/flink/flink-docs-stable/dev/execution_plans.html) for the file source operator | "Reading Configuration from File" |
| uid | UID assigned to the file source operator | "ReadingConfigurationFromFile" |
| mode | How the operator must [process the file](https://ci.apache.org/projects/flink/flink-docs-release-1.8/api/java/org/apache/flink/streaming/api/functions/source/FileProcessingMode.html) | PROCESS_CONTINUOUSLY |
| interval | How often check for modification in ms | 1000 |
| parallelism | parallelism for the file source operator | 1 |

For a complete example, [JsonFileConsumerTest](https://github.com/fabricalab/streaming-flink-file-source/blob/master/src/test/java/it/fabricalab/JsonFileConsumerTest.java) contanins unit and integration test that explain how the library works.
