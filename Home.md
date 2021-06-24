Welcome to the source-grid wiki!

## For What ?

SourceGrid listen git repository changes, parse source file and persist systax tree to database (nosql)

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

<Github repository>
  // Push event
 [...Commit] ----- WebHook ----> [ Sourcegrid-Listener ] ==> SourceFile.java          ----> [ Sourcegrid-Stream ] == (Syntax tokens) ==> <Apache Kafaka>
                                                         ==> SecondSourceFile.java
                                                         ==> ...
                                                         ==> OtherSourceFile.java

