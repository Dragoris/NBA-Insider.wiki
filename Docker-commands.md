# Images
### list images
```docker images -a```

### remove images
```docker rmi <image-name>```

### delete "dangling" images (<none>)
```docker image prune```
# Containers
### List all containers

```docker container list -a```

### delete container
`docker container rm <container_name>`

### list running containers

```docker container list```
or
```docker ps```

### run containers
```docker run --name <container-name> <image-name-to-run-from>```

ex.

```docker run nba```

This creates a running container with a random name from the image "nba"

```docker run --name nba-app --publish 8080:8080 nba```

This creates a running container named "nba-app" that allows the image to use port 8080, also the last argument is the source image

### To run it in the background use the -d option
```docker run --name nba-app -d -p 8080:8080 nba```

# Steps to create an image out of our NBA app
* cd to root of porject directory (ex. nba-insider/)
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

```docker build -t nba-test --target test .```