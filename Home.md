Welcome to the source-grid wiki!

## For What ?

SourceGrid listen git repository changes, parse source file and persist systax tree to database (nosql)

## Architecture

- sourcegrid-listener : Listen the repository changes, and stream source file into queue 
- sourcegrid-stream: poll queue and parse source file. Syntax tree is streamed
- sourcegrid-logstash: persist queue into database



