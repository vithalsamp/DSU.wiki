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

