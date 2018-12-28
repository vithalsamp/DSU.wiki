Apache hive is the data warehouse on top of hdfs. Hive use HiveQL to interact with the tables data. Hive provides two interactive shells Hive or beeline.  

## Connect to Hadoop Cluster

We will be using open source SSH client tool putty to connect to Hadoop cluster.

Steps:

* Open putty adn enter IP address of Hadoop cluster in HostName box and click on open button that will be enable by default. Note, let the port number be 22.
* Select 'yes' if you get popup
* Enter provided hadoop cluster username
* Enter provided hadoop cluster Password 

## Connect to Hive
You can connect to hive by executing ‘hive’ command on terminal. You can also use ‘beeline’ command if you have remote hiveserver2.

`$hive `

Or

`Beeline`

`beeline> !connect jdbc:hive2://`

## Hive Crete Database in Hive
You can use create database command to create new database on hive server. HiveQL Syntax is very much similar to the SQL 1999.
Check if any hive database already created using show databases command:

`show databases;`

## Create Hive Database:

`create database dsu;`

_Note: Try to create unique database. something like DSU_yourname

## Connect to database
You must connect to database that you created in previous step

`use dsu;`

## List tables in Database

List all Tables in connected database

`show tables;`

## Create Tables in Hive server

You can use _'create table'_ command to create new table in hive.

`create table student(ID int, name string);`

## Insert data into table

Just like SQL, you can use INSERT INTO command to insert data into Hive tables.

`insert into student values (1,'Ram'),(2,'Shyam'),(3,'Bhim');`

## Fetch records from Table

Use _'SELECT'_ clause to fetach records from the tables.

`select * from student;`

## Create Table with ROW FORMAT

Create table with ROW FORMAT (delimited/fixed width). Row format is the type of data that you are trying to insert into tables. For e.g. CSV, pipe seperated, tab seperated etc.

`create table student2(ID int, name string)`
`ROW FORMAT SERDE `
`'org.apache.hadoop.hive.serde2.OpenCSVSerde' `
`STORED AS TEXTFILE ;`

## Load Data from File

LOAD data from local path. This option is useful when you have file and that needs to be loaded into already created table.

To load data into table use below command:

`LOAD DATA LOCAL INPATH '/home/ubuntu/hive/simple_stud_data.csv' INTO TABLE student2;`

To truncate and load data into table use below command:

`LOAD DATA LOCAL INPATH '/home/ubuntu/hive/simple_stud_data.csv' OVERWRITE INTO TABLE student2;`

Now let us check how to load HDFS file into Hive tables

## Load Data from HDFS file

Create HDFS directory. You can use below command to create hdfs directory. Make sure you create unique directory otherwise you may end up getting error.

`hdfs dfs -mkdir /user/ubuntu/student`

## Transfer Local File to HDFS

Copy file to hdfs directory. Now copy local file to HDFS directory.

`hdfs dfs -copyFromLocal simple_stud_data.csv /user/ubuntu/student`

## Create Table Student3

Create another student table to load data from hdfs

`create table student3(ID int, name string)`
`ROW FORMAT SERDE `
`'org.apache.hadoop.hive.serde2.OpenCSVSerde' `
`STORED AS TEXTFILE ;`

LOAD data from hdfs. This is one of the widely used method to insert data into Hive tables

Insert only:

`LOAD DATA INPATH '/user/ubuntu/student/simple_stud_data.csv' INTO TABLE student3;`

Truncate and insert fresh records:

`LOAD DATA INPATH '/user/ubuntu/student/simple_stud_data.csv' OVERWRITE INTO TABLE student3;`

_Note: in case of hdfs path, file will be deleted after data is loaded to table_
