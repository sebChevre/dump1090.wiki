# Launch application background linux tasks
`cd /volume1/Java/dump1090`

`nohup java -Djava.util.logging.config.file=config/logging.properties -jar dump1090-ws-1.0.jar > /dev/null 2>&1 &`