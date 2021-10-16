Run docker of mysql with docker compose.
see docker wiki for more info

once mysql server is running connect to it with mysql workbench installed on the local host, or use linux cmd line with "mysql-client-core-5.7" package as this example:

`mysql -h localhost -P 3306 --protocol=tcp -u root --password="password"`

example:
```
jason@ubuntu-vm:~/git/NBA-Insider/nba-insider$ mysql -h localhost -P 3306 --protocol=tcp -u root --password="password"
mysql: [Warning] Using a password on the command line interface can be insecure.
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 20
Server version: 8.0.23 MySQL Community Server - GPL

Copyright (c) 2000, 2021, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> select * from db.dummy
    -> ;
+---------------+----------+
| iddummy-table | dummycol |
+---------------+----------+
|             1 | dummy1   |
|             2 | dummy2   |
|             3 | dummy 3  |
+---------------+----------+
3 rows in set (0.01 sec)

mysql> 
```

To connect to the mysql server in bash cmd line:
```
jason@ubuntu-vm:~/git/NBA-Insider/nba-insider$ docker container list
CONTAINER ID   IMAGE                 COMMAND                  CREATED       STATUS          PORTS                                                  NAMES
8591db102794   mysql:8.0.23          "docker-entrypoint.s…"   2 weeks ago   Up 28 minutes   0.0.0.0:3306->3306/tcp, :::3306->3306/tcp, 33060/tcp   nba-insider_db_1
e74c28c50f4d   nba-insider_backend   "java -jar target/de…"   2 weeks ago   Up 28 minutes   0.0.0.0:8080->8080/tcp, :::8080->8080/tcp              nba-insider_backend_1
jason@ubuntu-vm:~/git/NBA-Insider/nba-insider$ docker exec -it 8591db102794 bash -l
root@8591db102794:/# 
root@8591db102794:/# 
root@8591db102794:/# 
root@8591db102794:/# 
root@8591db102794:/# ls
bin   dev			  entrypoint.sh  home  lib64  mnt  proc  run   srv  tmp  var
boot  docker-entrypoint-initdb.d  etc		 lib   media  opt  root  sbin  sys  usr
root@8591db102794:/# pwd
/
root@8591db102794:/# vi docker-entrypoint-initdb.d/
bash: vi: command not found
root@8591db102794:/# cat docker-entrypoint-initdb.d/
cat: docker-entrypoint-initdb.d/: Is a directory
root@8591db102794:/# ls docker-entrypoint-initdb.d/
root@8591db102794:/# 
```
Add a .sql schema file in docker-entrypoint-initdb.d/ within the container

Idea: create the scheme within the springboot project. Use docker compose config file to copy this file into the mysql container.