Via `JsonFileConsumerConfig` it's possible to configure the following properties:  

| Name | Description | Default Value |
|---|---|---|
| operatorName  | the name displayed in the [execution plan](https://ci.apache.org/projects/flink/flink-docs-stable/dev/execution_plans.html) for the file source operator | "Reading Configuration from File" |
| uid | UID assigned to the file source operator | "ReadingConfigurationFromFile" |
| mode | How the operator must [process the file](https://ci.apache.org/projects/flink/flink-docs-release-1.8/api/java/org/apache/flink/streaming/api/functions/source/FileProcessingMode.html) | PROCESS_CONTINUOUSLY |
| interval | How often check for modification in ms | 1000 |
| parallelism | parallelism for the file source operator | 1 |

For a complete example, [JsonFileConsumerTest](https://github.com/fabricalab/streaming-flink-file-source/blob/master/src/test/java/it/fabricalab/JsonFileConsumerTest.java) contanins unit and integration test that explain how the library works.
