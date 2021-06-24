## images
### list images
```docker images -a```

### remove images
```docker rmi <image name>```

### delete "dangling" images (<none>)
```docker image prune```
## containers
### List all containers

```docker container list -a```

### list running containers

```docker container list```
```docker ps```
## build containers from images
# Steps to create an image out of our NBA app
* cd to root of porject directory (i.e. nba-insider/)
* Create dockerfile in root of project directory (where mvnw is)
```
jason@ubuntu-vm:~/git/NBA-Insider/nba-insider$ cat dockerfile
FROM openjdk:16
COPY . /usr/src/nba-insider
WORKDIR /usr/src/nba-insider
CMD ["java", "-jar", "target/demo-0.0.1-SNAPSHOT.jar"]
```
* build the docker image

```docker build -t nba .```

* run the docker image

```docker run --name spring-server --publish 8080:8080 nba```

* run the docker image in the background

```docker run --name spring-server -d -p 8080:8080 nba```

https://docs.docker.com/engine/reference/builder/

* Build test image

```docker build -t nba .```