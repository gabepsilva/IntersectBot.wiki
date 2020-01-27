### ### # Welcome to the IntersectBot wiki!

**Authenticate vm in google container register -  run in all nodes**

https://cloud.google.com/container-registry/docs/advanced-authentication

**Swarm commands**

` docker swarm join --token SWMTKN-1-16g1zqefr6cpen78tmczxmjil6ejqwutx487d129suxegsthoh-0pqn30sz4ea3v1zlcu7081l63 10.128.0.6:2377`

`docker service ls`

`docker service create --replicas 3 --name le-bot -p 80:8000 --network bot-net --with-registry-auth  gcr.io/axpress/github.com/gabrielpsilva/intersectbot:latest`

`docker service rm le-bot`

`docker node ls`

`docker service ps le-bot`

`docker network create --driver overlay bot-net`

`docker network ls`

`docker service inspect le-bot -f "{{ .Endpoint.VirtualIPs }}"`


**database service**
docker service create \
--name db \
-e MYSQL_ROOT_PASSWORD=123 \
-p 3306:3306 \
--replicas 1 \
--network bot-net \
--placement-pref 'spread=node.hostname.node1' \
mysql:8.0.19

