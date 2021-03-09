# Initializing MySQL Northwind Subset Test Database Locally
1) Clone the repository
2) Log in to the local MySQL instance:
```bash
$ mysql -u root
```
3) Load into the MySQL instance either the original Northwind subset script *with* foreign keys included (`northwind-setup.sql`) or the version *without* foreign keys included (`northwind-nofks-setup.sql`):
```bash
mysql> source path/to/script/northwind-nofks-setup.sql;
```