Run docker of mysql with docker compose.
see docker wiki for more info

once mysql server is running connect to it with mysql workbench installed on the local host, or use linux cmd line with "mysql-client-core-5.7" package as this example:

`mysql -h localhost -P 3306 --protocol=tcp -u root --password="passowrod"`