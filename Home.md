Welcome to the source-grid wiki!

## For What ?

For fun. 
SourceGrid listen git repository changes, parse source file and persist systax tree to nosql database.

## Architecture

### Modules
- sourcegrid-listener : Listen the repository changes, and stream source file into queue 
- sourcegrid-stream: poll queue and parse source file. Syntax tree is streamed
- sourcegrid-logstash: persist queue into database

### Bricks
- Apache Kafka : Queue
- Kafka Stream: Stream Events
- Neo4j/Elasticsearch : Data store

### Events

