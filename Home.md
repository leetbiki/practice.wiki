Docker Notes:

`sudo docker ps ` -- lists all running docker containers on the host
`sudo docker image ls` -- list all available docker images

`sudo docker exec -it <container_id> bash` -- create a bash terminal on docker container to execute commands

docker kafka commands:

## List all kafka topics
`sudo docker exec -i <container_id> kafka-topics --bootstrap-server :9092 --list` 

## Create kafka topic
`sudo docker exec -i <container_id> kafka-topics --bootstrap-server :9092 --create --topic <topic> --replication-factor <number> --partitions <number>`

## Delete kafka topic
`sudo docker exec -i <container_id> kafka-topics --bootstrap-server :9092 --delete --topic <topic>`

## List all kafka consumer groups
`sudo docker exec -it <container_id> kafka-consumer-groups --bootstrap-server :9092 --list`

## To check status of a consumer group
`sudo docker exec -it <container_id> kafka-consumer-groups --bootstrap-server :9092 --group <group_id> --describe`

## List all messages from a topic from beginning
`sudo docker exec -it <container_id> kafka-console-consumer --bootstrap-server :9092 --topic <topic> --from-beginning --property print.key=true --property print.value=true`

Above works fine for String based key/values, for custom object, you will need proper deserialisers. Example:
`sudo docker exec -it <container_id> kafka-console-consumer --bootstrap-server :9092 --topic <topic> --from-beginning --property print.key=true --property print.value=true --key-deserializer org.apache.kafka.common.serilization.StringDeserializer --value-deserializer org.apache.kafka.common.serilization.StringDeserializer`


## To check number of active messages per partition in topic
`sudo docker exec -it <container_id> kafka-console-consumer --bootstrap-server :9092 --topic <topic>`

To get sum,
`sudo docker exec -it <container_id> kafka-console-consumer --bootstrap-server :9092 --topic <topic> | awk -F':' '{sum+=$3;} END{print sum;}'`


## Reset offset scenarios
Consider the following as reset-offset scenarios for input topics:

by-duration
from-file
shift-by
to-datetime
to-earliest
to-latest
to-offset

Example:
`sudo docker exec -it <container_id> kafka-consumer-groups --bootstrap-server :9092 --topic <topic> --group <group_id> --reset-offsets --to-latest --all-topics --execute`









