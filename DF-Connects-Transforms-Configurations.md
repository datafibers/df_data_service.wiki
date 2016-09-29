# Connects Config
### File Streaming Source
    {
        "connector.class": "org.apache.kafka.connect.file.FileStreamSourceConnector",
        "file": "openrecipes.json",
        "tasks.max": "1",
        "name": "local-file-source",
        "topic": "finance"
    }
### File Streaming Sink
    {
        "connector.class": "org.apache.kafka.connect.file.FileStreamSinkConnector",
        "file": "openrecipes_sink.json",
        "tasks.max": "1",
        "name": "local-file-sink",
        "topic": "finance"
    }

# Transform Config
### Flink Stream SQL
    {
        "group.id":"consumer3",
        "data.format.input":"json_string",
        "data.format.output":"json_string",
        "avro.schema.enabled":"false",
        "column.name.list":"symbol,name",
        "column.schema.list":"string,string",
        "topic.for.query":"finance",
        "topic.for.result":"stock",
        "trans.sql":"SELECT STREAM symbol, name FROM finance"
    }

* "group.id": Kafka consumer id
* "data.format.input": Available value are "json_string" and "json"
* "data.format.output": Available value are "json_string" and "json"
* "avro.schema.enabled": Whether AVRO schema is enabled, "false" is default.
* "column.name.list":"symbol,name",
* "column.schema.list":"string,string",
* "topic.for.query":"finance",
* "topic.for.result":"stock",
* "trans.sql":"SELECT STREAM symbol, name FROM finance"