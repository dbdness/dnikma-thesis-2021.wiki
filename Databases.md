# Norhwind
#### Initializing MySQL Northwind Subset Test Database Locally
1) Clone this repository (and pull latest changes)
2) From a terminal, `cd` into the cloned repository folder
3) Load into the MySQL instance either the original Northwind subset script *with* foreign keys included (`northwind-setup.sql`) or the version *without* foreign keys included (`northwind-nofks-setup.sql`):
```bash
$ mysql -u root -t < infrastructure/norhwind/northwind-nofks-setup.sql
```

# MySQL Sakila
#### Initializing the modified MySQL Sakila Test Database Locally
1) Clone this repository (and pull latest changes)
2) From a terminal, `cd` into the cloned repository folder
3) Run the following command to load the dataset into the local MySQL instance:
```bash
$  mysql -u root -t < infrastructure/sakila/sakila-dic-schema.sql && mysql -u root -t < infrastructure/sakila/sakila-dic-data.sql
```