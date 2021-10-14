Run docker of mysql with docker compose.
see docker wiki for more info

once mysql server is running connect to it with mysql workbench installed on the local host, or use linux cmd line with "mysql-client-core-5.7" package as this example:

`mysql -h localhost -P 3306 --protocol=tcp -u root --password="passowrod"`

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