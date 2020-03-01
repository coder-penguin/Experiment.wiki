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