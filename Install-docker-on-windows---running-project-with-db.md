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

* Do Step 6
> Click on the hyperlink 'Ubuntu 18.04 LTS'
> It will take you to your windows store on your PC. It sucks. Say you don't have an account, if they ask. Click 'Get' and then I think that above the icon logo there will be a popup with a link to download, if not I guess mine just started automatically.

Open Windows search and open 'Ubuntu 18.04 LTS'

Then follow this to add your user name and password.
https://docs.microsoft.com/en-us/windows/wsl/setup/environment#set-up-your-linux-user-info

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

jason@ubuntu-vm:~/git/NBA-Insider/nba-insider$ cat docker-compose.yml 
services:
        web:
                image: nba
                ports:
                        - "8080:8080"
                networks:
                        - nbaNetwork
                depends_on:
                        - mysqldb

        mysqldb:
                image: mysql
                networks:
                        - nbaNetwork
                environment:
                        - MYSQL_ROOT_PASSWORD=password
                        - MYSQL_DATABASE=db

networks:
        nbaNetwork:
```

The config files specify the images we will run and with what parameters. Now we have to create these images with the same names. First we must take care of the **dependencies** first.

### 1. create and run the database image

`docker run --name mysql -e MYSQL_ROOT_PASSWORD=password -e MYSQL_DATABASE=db -p 3360:3360 mysql:8.0.23`

### 2. package the project

`./mnvw verify` -- to check if it builds correctly

`./mvnw package` -- to make the jar

NOTE: Don't do step 3 yet... don't want to instances of the db running. Step 1 is just to make the jar file. We need to stop that image, and then we can run docker compose.
### 3. Run docker compose!
`docker compose up`

**Use ctrl-c to quit**
If this doesn't work then I think it's because we have images running that are using the same name. Gotta do some housekeeping before we have fun.

