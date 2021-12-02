# Steps on how to install docker on windows

https://docs.docker.com/desktop/windows/install/

**Click big blue button**

### Follow along with this guide
https://docs.docker.com/desktop/windows/install/#install-docker-desktop-on-windows

**Yay! Congrats!** 

### Troubleshooting for install
Noticed docker didn't start with an error that it was missing the WSL update package

* Started from Step 4 of this guide
> https://docs.microsoft.com/en-us/windows/wsl/install-manual#step-4---download-the-linux-kernel-update-package
> Click the hyperlink 'WSL2 Linux kernel update package for x64 machines'
> Install the update

* Do step 5 as administrator
> (right click powershell to run as administrator)

Reboot your machine

Try to start docker again. Work?
Yay! You now have docker working on a windows machine after some slight windows fuckery.

### Switch to docker branch
**Technically, I think we could replace all of the steps below with "docker compose up". Thing is right now we need to package the project in a jar file with maven (mvnw). For now we gotta package the project. To package the project you need to run the db...etc.**
```
jason@ubuntu-vm:~/git/NBA-Insider/nba-insider$ git branch -a
* docker
  main
  mysql
  remotes/origin/HEAD -> origin/main
  remotes/origin/adams-tree
  remotes/origin/adams-tree-too
  remotes/origin/docker
  remotes/origin/main
  remotes/origin/mock-data
  remotes/origin/mysql

jason@ubuntu-vm:~/git/NBA-Insider/nba-insider$ git checkout docker
Switched to branch 'docker'
Your branch is up to date with 'origin/docker'.

jason@ubuntu-vm:~/git/NBA-Insider/nba-insider$ ls
docker-compose.yml  dockerfile  mvnw  mvnw.cmd  pom.xml  src  target

jason@ubuntu-vm:~/git/NBA-Insider/nba-insider$ cat dockerfile 
FROM openjdk:16 as base
COPY . /usr/src/nba-insider
WORKDIR /usr/src/nba-insider

FROM base as test
CMD ["./mvnw", "test"]

FROM base as prod
CMD ["java", "-jar", "target/demo-0.0.1-SNAPSHOT.jar"]
```

### 1. create and run the database image

`docker run --name mysql -e MYSQL_ROOT_PASSWORD=password -e MYSQL_DATABASE=db -p 3306:3306 mysql:8.0.23`

-------------------------------------------------
Stop! Below is for if you want to run the nba-insider app in docker. You can run your nba-insider app on your own and use the "dockerized" db. Just make sure that your application.properties is pointing to the name of the db container you created.

### 2. package the project

`./mvnw verify` -- to check if it builds correctly

`./mvnw package` -- to make the jar

NOTE: Please ensure that the 'mysql' container created in step 1 above is running when you run the mvnw commands.

### 3. create the nba-insider image

`docker build -t nba`

NOTE: be in the same directory as dockerfile

### 4. run the nba-insider app

`docker run --name nba -d -p 8080:8080 nba`