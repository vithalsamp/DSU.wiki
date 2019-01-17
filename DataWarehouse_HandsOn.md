For the Hands on part, we will be using IBM Netezza Data warehouse appliance.

## About Netezza

IBM Netezza is a MPP (Massively Parallel Processing) machine and was designed to meet data warehouse requirement.

The IBM Netezza data warehouse appliance includes a highly optimized SQL that is called IBM Netezza Structured Query Language (SQL). You can use the SQL commands to create and manage your Netezza databases, user access and permissions for the databases, and to query the contents of the databases

Netezza _nzsql _is implemented using PostgreSQL and support industry standard SQL 1999.

## Connect to Netezza appliance

We will be using open source SSH client tool putty to connect to Netezza server.

Steps:

* Open putty adn enter IP address of Netezza host machine in HostName box and click on open button that will be enable by default. Note, let the port number be 22.
* Select 'yes' if you get popup
* Enter provided Netezza username
* Enter provided Netezza Password 

## Connect to nzsql

You must connect to Netezza nzsql to execute any SQL commands. Type nzsql on the terminal to connect netezza server.

`$ nzsql`

## List Databases on Netezza

You can list all the databases available on Netezza by executing \l on Netezza terminal.

`SYSTEM.ADMIN(ADMIN)=> \l`

## Create DataBase

You can use CREATE DATABASE command to create database in Netezza appliance.

`SYSTEM.ADMIN(ADMIN)=> create database NEWTPCDS;` # probably replace NEWTPCDS with your first name to make DB unique

## Connect to DataBase

You can connect to above created database by executing below command.

`SYSTEM.ADMIN(ADMIN)=> \c NEWTPCDS`

## Create table

You can create table by using CREATE TABLE command:

`NEWTPCDS.ADMIN(ADMIN)=> create table test(col1 int, col2 int);`

## Insert Data into Netezza Tables

Use INSERT INTO command to insert data into Netezza tables.

`NEWTPCDS.ADMIN(ADMIN)=> insert into test values(1,1);`

`NEWTPCDS.ADMIN(ADMIN)=> insert into test values(1,2);`

`NEWTPCDS.ADMIN(ADMIN)=> insert into test values(1,3);`

## Fetch Records from Tables

Use SELECT clause to fetch records from tables.

`NEWTPCDS.ADMIN(ADMIN)=> select * from test;`

## Drop Netezza Tables

You can drop Netezza table using DROP TABLE command.

`NEWTPCDS.ADMIN(ADMIN)=> drop table test;`

**You got taste of Netezza commands. Let us build data warehouse:**

## Execute DDLs

We have create bunch of table structures for you. You can create those tables by simply executing **_tpsds.sql_**. File is probably located at _/export/home/nz/tpcds/v2.10.0rc2/tools_ location.

`NEWTPCDS.ADMIN(ADMIN)=> \i tpcds.sql;`

## Exist nzsql

Now exit Netezza nzsql. Use below command to exit.

`NEWTPCDS.ADMIN(ADMIN)=> \q`

## Load Data

You have DDL's in place, now load data into Netezza Tables using nzload utility. Data files are preferably located at _/export/home/nz/datatpcds_.

Navigate to location where data files are stored.

`$ cd /export/home/nz/datatpcds`

Load any one file into to respective table. For e.g. to load STORE table execute below command:

`$ nzload  -db NEWTPCDS -t STORE -df store.dat -delim '|'`
