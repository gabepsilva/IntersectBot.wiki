## Prerequisites 

In order to auto-scale, you will need a Docker image of the application. Please follow instructions on section
[Managing build and deployment](https://github.com/gabrielpsilva/IntersectBot/wiki/Managing-build-and-deployment)

You can read more about Docker in swarm mode at [Docker docs](https://docs.docker.com/engine/swarm/). Also, there are these great references

* [docker-swarm-tutorial-b67470cf8872](https://rominirani.com/docker-swarm-tutorial-b67470cf8872)
* [docker-swarm-tutorial-for-beginners](https://takacsmark.com/docker-swarm-tutorial-for-beginners/)


# Setting up Docker swarm mode
SSH into your master node and initialize swarm mode
```bash
docker swarm init --advertise-addr <node ip here>
# take note of the output you will need it for next step
```
SSH into the secondary/slave/worke nodes to join your cluster
```bash 
docker swarm join --token SWMTKN-1-16g1zqefr6cpen...ea3v1zlcu7081l63 10.128.0.6:2377
```
# Run your services
Back to the master node you should be ready to set your service up

**Application service**
```bash
docker network create --driver overlay <network name>
docker network ls
docker node ls
docker service create --replicas 3 --name <service name> -p 80:8000 --network bot-net --with-registry-auth
docker service ls
docker service ps <service name>
```

In case you need to delete or recreate your services
```bash
docker service rm <service name>
docker network rm <service name>
```

**Database service**
```bash
database service docker service create
--name db
-e MYSQL_ROOT_PASSWORD=123
-p 3306:3306
--replicas 1
--network bot-net
--placement-pref 'spread=node.hostname.node1' #not ideal but at least force the database to be always in the same node
mysql:8.0.19
```