# Connects Config
### File Streaming Source
{
  "connector.class": "org.apache.kafka.connect.file.FileStreamSourceConnector",
  "file": "openrecipes.json",
  "tasks.max": "1",
  "name": "local-file-source",
  "topic": "finance"
}
