# Database
Here are the steps for MySQL installation.

### MySQL Installation

**Mac OS X:**
```
brew install mysql
```

If you ever need to uninstall it, do this:
```
brew uninstall mysql
```

**Linux:**
```
apt-get install mysql-server
```

### Using MySQL Server

**Mac OS X:**


To start the server:
```
mysql.server start
```

or, if you prefer GUI over terminal, go to System Preferences > MySQL > "Start MySQL Server"

To shutdown the server:
```
mysql.server stop
```

or just go to System Preferences > MySQL > "Stop MySQL Server"

>**Tip:** use Spotlight Search and type in MySQL and it should show you MySQL in System Preferences

**Linux:**

When first setting up MySQL, you will set a user and password, by default, the username is root, and a password can be set.

To launch MySQL from the command line:
```
mysql -u <username> -p
````
If you do not have a password, -p is not needed.

Once MySQL is loaded, a command line interface will appear like so:
```
mysql> 
```
To exit the server:
```
mysql> exit
```

### MySQL Commands
>**Note:** These commands are for the command line interface for MySQL

Once in MySQL, you can list all databases by typing:
```
mysql> show databases;
```
To create a database:
```
mysql> create database example_db;
```
Once created, you can select which database to use:
```
mysql> use example_db;
```
Once a database is chosen, you can run SQL commands in the interface as well as view tables.

To view tables;
```
mysql> show tables;
```

To create a table:
```
mysql> create table <table_name> ([(attribute_name attribute_type)])
```

To drop a table:
```
mysql> drop table <table_name>;
```

You can define more attributes such as AUTO_INCREMENT and PRIMARY KEY here as well. For further information on making tables, follow this link: [Creating Tables](https://dev.mysql.com/doc/refman/5.5/en/creating-tables.html)