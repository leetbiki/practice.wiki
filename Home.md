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


