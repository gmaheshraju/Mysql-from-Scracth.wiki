Welcome to the Mysql-from-Scracth wiki!

query to show all the databases in mysql workbench

### **show databases;**

query to select the specific database

### **use testdb**(name of the database);


create a new table 
### **create table users(username varchar(50),age int(3));**

query to show all the tables in specific database
### **use testdb(database name)**
### **show tables;**

query to know the table structure
### **describe users(table name);**
### **desc users(table name);**

Insert values into users table

### **insert into users(username,age) values("Mahesh",100);**
### **insert into users(username,age) values("Test",20);**

Insert multiple rows into users table

**### ### ### **insert into users(username,age) values("test1",10),("test2",20),("t**est3",30);**

select query to get all the data from users table

### **select * from users;**
