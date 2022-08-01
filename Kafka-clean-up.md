## To clean up/expire messages on kafka topic 


## Save the topic retention.ms 
`sudo docker exec -i <container_id> kafka-configs --bootstrap-server :9092 --describe --all --topic <topic>` 

Copy the property rentention.ms=<TIME> from the o/p, this should be used at end of exercise to revert back to original configuration.

## Alter topic retention.ms value
`sudo docker exec -i <container_id> kafka-configs kafka-configs --bootstrap-server :9092 --alter --add-config retention.ms=100 --topic <topic>`

## Above command will take a while to expire all messages, so to verify all messages are expired on topic, run below commands to check o/p is same for these commands

`sudo docker exec -i <container_id> kafka-run-class kafka.tools.GetOffsetShell --broker-list localhost:9092 --topic <topic> --time -1`

`sudo docker exec -i <container_id> kafka-run-class kafka.tools.GetOffsetShell --broker-list localhost:9092 --topic <topic> --time -2`

## Revert to original retention.ms
`sudo docker exec -i <container_id> kafka-configs kafka-configs --bootstrap-server :9092 --alter --add-config retention.ms=<TIME> --topic <topic>`


