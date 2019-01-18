Apache Pig is a platform for analyzing large data sets that consists of a high-level language for expressing data analysis programs, coupled with infrastructure for evaluating these programs

## Connect to Hadoop Cluster

We will be using open source SSH client tool putty to connect to Hadoop cluster.

Steps:

* Open putty adn enter IP address of Hadoop cluster in HostName box and click on open button that will be enable by default. Note, let the port number be 22.
* Select 'yes' if you get popup
* Enter provided hadoop cluster username
* Enter provided hadoop cluster Password 

## Running Pig

You can run Pig in interactive mode using the Grunt shell. Invoke the Grunt shell using the "pig" command and then enter your Pig Latin statements and Pig commands interactively at the command line.

Run pig in local mode if file is stored in local

`pig -x local`

**For your information only**

You can run pig in various modes

/* local mode */

`$ pig -x local`
 
/* Tez local mode */

`$ pig -x tez_local`
 
/* Spark local mode */

`$ pig -x spark_local`

/* mapreduce mode */

`$ pig`

or

`$ pig -x mapreduce`

/* Tez mode */

`$ pig -x tez`

/* Spark mode */

`$ pig -x spark `

## Load driver CSV data into Pig Variable

Go to `/home/ubuntu/pig/driver_data` directory

Use LOAD command to load CSV Data into pig variables. Note that, file should be present in local directory.

`drivers = LOAD '/home/ubuntu/pig/driver_data/drivers.csv' USING PigStorage(',');`

## Filter out data

Filter out unwanted data.

`raw_drivers = FILTER drivers BY $0>1;`

## Get only driverId and name

You can use FOREACH pig latin command to get only required columns.

`drivers_details = FOREACH raw_drivers GENERATE $0 AS driverId, $1 AS name;`

## Load Timesheet CSV file

Load timesheet.csv into pig variable 

`timesheet = LOAD 'timesheet.csv' USING PigStorage(',');`

## Filter out data

Just like above step filter out unwanted data

`raw_timesheet = FILTER timesheet by $0>1;`

## Get only required columns

Get only driverId, hours_logged, miles_logged

`timesheet_logged = FOREACH raw_timesheet GENERATE $0 AS driverId, $2 AS hours_logged, $3 AS miles_logged;`

## Pig Group By command

Group records by driverId

`grp_logged = GROUP timesheet_logged by driverId;`

## Calculate SUM in PIG latin

Calculate some of hours_logged and miles_logged.

`sum_logged = FOREACH grp_logged GENERATE group as driverId,`
`SUM(timesheet_logged.hours_logged) as sum_hourslogged,`
`SUM(timesheet_logged.miles_logged) as sum_mileslogged;`

## Join Two Data Sets

Pig Latin supports joining two data sets based on common columns

`join_sum_logged = JOIN sum_logged by driverId, drivers_details by driverId;`

`join_data = FOREACH join_sum_logged GENERATE $0 as driverId, $4 as name, $1 as hours_logged, $2 as miles_logged;`

## Dump Result to Terminal

You can use dump pig latin command to display the content of pig variables

`dump join_data;`