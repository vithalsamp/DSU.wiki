As Hadoop is open source, many people are developing tools to manage the cluster

# Apache Ambari

Apache Ambari is one of the graphical tool used to manage Hadoop clusters. Industry leader like IBM, Hortnaworks etc are using Ambari to manage their clusters.

Whenever possible Ambari should be used to manage clusters.

## Hadoop has two main areas of administration

* YARN Resource Manager
* HDFS File System

Other application tools like Hive, Spark, Map-Reduce have their own management and configuration files such as;

* **core-default.xml** : _System wide properties_
* **hdfs-default.xml** : _HDFS properties_
* **mapred-default.xml** : _Properties for YARN mapReduce properties_
* **yarn-default.xml** : _YARN properties_

You can use locate file using below command.

`locate yarn-default.xml`

You can find more about property files at [http://hadoop.apache.org/docs/current/](http://hadoop.apache.org/docs/current/)

# Basic Hadoop YARN Administration

Hadoop YARN has many built-in administration tools. 

The main administration command used is `yarn rmadmin`.

`yarn rmadmin -help`

Above command will display various options available with rmadmin command.

## Decommissioning YARN Nodes

If a NodeManager host/node needs to be removed from the cluster, it should be decommissioned first. You can easily decommission nodes from Ambari UI if node is still responding.

In Ambari:

Hosts view > host > decommission from pull down menu

## YARN WebProxy

The web application proxy is separate proxy server in YARN that addresses security issues with web application on ApplicationMaster.

By default, it runs as a part of resource manager, but can be configured to run in a stand alone more as well.

Add `yarn.web-proxy.address` property to **yarn-site.xml** file.

## Managing YARN Jobs

You can manage YARN jobs using `yarn application` command.

`yarn application -help`

Above command will display usage of `yarn application` command.

## Setting Container Memory

YARN manages application resource containers over the entire cluster.

Container memory can be set by using adding below properties to **yarn-site.xml** file.

* **yarn.nodemanager.resource.memory-mb** : amount of memory NodeManger can use for container.
* **scheduler.minimum-allocation-mb** : Smallest container allowed by the ResourceManager (default 1024MB).
* **yarn.maximum-allocation-mb** : Largest container allowed by the ResourceManager (default 8192 MB).

## Setting Container Cores

You can set number of cores for container using following properties in **yarn-site.xml**.

* **yarn.scheduler.minimum-allocation-vcores** : Minimum virtual CPU core allocation for container. Default 1.
* **yarn.scheduler.maximum-allocation-vcores** : Minimum virtual CPU core allocation for container. Default 32.
* **yarn.nodemanager.resource.cpu-vcores** : Number of CPU cores that can be allocation to container. Default 8.

## Setting MapReduce Properties

Map and Reduce container properties can be set by adding following properties in **mapred-site.xml** file.

* **mapred.child.java.opts** : Provides larger or smaller heap size for child jvms of maps
* **mapreduce.map.memory.mb** : Resource limit for maps. Default 1536 MB.
* **mapreduce.reduce.memory.mb** : Larger heap size for child jvms of maps. Default 3072 MB.
* **mapreduce.reduce.java.opts** : Provides larger or smaller heap size for child reducers

# Basic HDFS Administration

Basic HDFS administration commands are explained below

## The NamedNode UI

There are many ways you can monitor health of HDFS. One of the easy way is through NamedNode user interface. UI is available at port 50070.

`http://localhost:50070`

Replace localhost with you actual NamedNode IP address.

You can alternatively check HDFS health from Ambari as well.

## Adding Users to HDFS

1. You can add new user to HDFS using `useradd` command.
 
`useradd -G <groupname> < username>`

Group name could be `hdfs`.

2. Create new username directory

`hdfs dfs -mkdir /user/<username>`

3. Provide account ownership to that user

`hdfs dfs -chown <username>:<groupname> /user/<username>`

## File System Health Check

You can check health of hdfs by using `fsck `command.

`hdfs fsck /`

Above commands checks the health of hdfs under '/'

## Balancing HDFS

Based on usage patter, number of data blocks across datanode may become unbalanced. 

for example, one data node might contain more number of blocks then other data node and it may cause processing bottleneck for that particular node.

You can use `hdfs balancer` command to balance block across different data node. 

login as super user. i.e.

`sudo su -hdfs`

and then run balancer.

`hdfs balancer`

By default, balancer will continue to rebalance the node until the number of data blocks on all nodes are within 10% of each other.

Alternatively, you can set threshold while re balancing.

`hdfs balancer -threshold 5`

## HDFS Safe Mode

When namenode starts, it load latest file system state from the fsimage and then applies edit log file. It then waits for all datanode to report back their blocks. During this wait time, namenode stays in safe mode i.e. read only state. It leaves safe mode automatically after datanodes have reported that all blocks are available.

Administrator can place HDFS on safe mode if he trying to debug some issue.

`hdfs dfsadmin -safemode enter`

Turn off safe mode

`hdfs dfsadmin -safemode leave`

If file system is corrupted, file system will not leave safe mode. You can check status using below command.

`hdfs dfsadmin -safemode get`

## Decommissioning HDFS Node

If you need to remove datanode, you must decommission it. You can use Ambari UI to decommission data node.

Hosts view > host > select decommission from drop down next to datanode

## HDFS Snapshots

HDFS snapshots are read-only point in time copies of HDFS. Common example of snapshot could be data backup.

Use below command to allow HDFS snapshot.

`hdfs dfsadmin -allowSnapshot /user/ubuntu/path`

For example,

`hdfs@node1:~$ hdfs dfsadmin -allowSnapshot /user/ubuntu/test_tab`

`Allowing snaphot on /user/ubuntu/test_tab succeeded`

create snapshot using below command.

` hdfs dfs -createSnapshot /user/ubuntu/path <name of snapshot>`

for example,

`hdfs@node1:~$ hdfs dfs -createSnapshot /user/ubuntu/test_tab test_snap_1`

`Created snapshot /user/ubuntu/test_tab/.snapshot/test_snap_1`

Go to namenode UI and check snapshot.

In case of original file is deleted, that can be restored using snapshot.

`hdfs dfs -cp /user/ubuntu/test_tab/.snapshot/test_snap_1 /user/ubuntu/test_tab`

You can delete snapshot using below command.

`hdfs dfs -deleteSnapshot /user/ubuntu/test_tab test_snap_1`

This document explains, commonly used administration commands.
