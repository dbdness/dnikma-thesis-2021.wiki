# Norhwind
#### Initializing MySQL Northwind Subset Test Database Locally
1) Clone the repository
2) Log in to the local MySQL instance:
```bash
$ mysql -u root
```
3) Load into the MySQL instance either the original Northwind subset script *with* foreign keys included (`northwind-setup.sql`) or the version *without* foreign keys included (`northwind-nofks-setup.sql`):
```bash
mysql> source path/to/script/northwind-nofks-setup.sql;
```

# MySQL Employees
#### Initializing MySQL Employees Subset Test Database Locally
1) [Zip download](https://github.com/datacharmer/test_db/archive/refs/heads/master.zip) the official MySQL Employees database from the [GitHub repository](https://github.com/datacharmer/test_db)
2) Unzip the archive and `cd` into it
3) Run the following command to load the dataset into a local instance:
```bash
$ mysql -u root -t < employees.sql
```