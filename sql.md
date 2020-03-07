### Preparation to use the scripts
1. Install MySQL.

   If you already have installed homebrew, type `brew install mysql`.

   If not, install homebrew beforehand.

2. Set up MySQL.

   Start with `mysql.server start`.

   Set up security settings with `mysql_secure_installation`

3. Log in MySQL.

   Type `mysql -u root -p`. 

4. Create a new database.

   `mysql> CREATE DATABASE [your database name];` 

   You can check if it created successfully: `mysql> SHOW DATABASES;`.

5. Create a new table.

   `mysql> USE [your database name];`

   `mysql> CREATE TABLE [table name] ([column name1] [type1], [column name2] [type2], ...)`

   You can select data types such as int, char and etc...

   You can check if it created successfully: `mysql> SHOW TABLES;`.

6. Insert data to the table.

   `mysql> INSERT into [table name] VALUES (data column1, data column2, ...), (data column1, data column2, ...), ...;`

   You can the table with `mysql> SELECT * FROM [table name];`

7. Update data

   If you want to update data already inserted, type `mysql> UPDATE [table name] SET [column name]=[new data];`.

   You can pick up the row to be updated with `WHERE [selection condition]`

8. Delete data

   If you want to delete data in the table, type `DELETE from [table name] WHERE [selection condition]`

   Or if you want to delete everything, type `TRUNCATE TABLE [table name]`

   If you need to delete the table itself, type `DROP TABLE [table name]`.

9. Make a backup

   You can make a backup with `mysqldump -u root -p [database name] > [file name]`

   You can restore a table from a backup with `mysqldump -u root -p [database name] < [file name]`


****** **example** ******

   `mysql> CREATE DATABASE example_db;`

   `mysql> USE example_db;`

   `mysql> CREATE TABLE animals (id int, name varchar(255), phylum int, class int);`

   `mysql> INSERT into animals VALUES (0,'lion',0,0),(1,'penguin',0,1),(2,'snake',0,2),(3,'frog',0,3),(4,'tuna',0,4);`

   `mysql> SELECT * FROM animals;`

   You can road the database:
 
   `mysqldump -u root -p example_db < example_db.dump`.