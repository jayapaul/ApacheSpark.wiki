Welcome to the ApacheSpark wiki!

com.simba.cassandra.jdbc4.Driver

 File "C:\Program Files\DataStax-DDC\apache-cassandra\bin\cqlsh", line 20
   python -c 'import sys; sys.exit(not (0x020700b0 < sys.hexversion < 0x0300000))' 2>/dev/null \
   
Installing Java 8 on Ubuntu   
   
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer

downgrade java 8 to java 7

 sudo apt-get purge oracle-java8-installer
 sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java7-installer
   
   
--------------------------

sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java7-installer

---------------------------   
   

echo "deb https://abc@xyz.com:password@debian.datastax.com/enterprise stable main" | sudo tee -a /etc/apt/sources.list.d/datastax.sources.list



gpg --keyserver pgpkeys.mit.edu --recv-key  350200F2B999A372      
gpg -a --export 350200F2B999A372 | sudo apt-key add -

or 

curl -L https://debian.datastax.com/debian/repo_key | sudo apt-key add -

sudo apt-get update  

sudo apt-get install dse-full

   or 

sudo apt-get install dse-full=4.6.12-1 dse=4.6.12-1 dse-hive=4.6.12-1 dse-pig=4.6.12-1 dse-demos=4.6.12-1 dse-libsolr=4.6.12-1 dse-libtomcat=4.6.12-1 dse-libsqoop=4.6.12-1 dse-liblog4j=4.6.12-1 dse-libmahout=4.6.12-1 dse-libhadoop-native=4.6.12-1 dse-libcassandra=4.6.12-1 dse-libhive=4.6.12-1 dse-libpig=4.6.12-1 dse-libhadoop=4.6.12-1 dse-libspark=4.6.12-1


 sudo vi /etc/default/dse
 
 HADOOP_ENABLED=1 - Designates the node as DataStax Enterprise analytics and starts the Hadoop Job Tracker and Task Tracker services.
 
 
 ubuntu@ip-10-0-0-66:~$ sudo service dse start
 * Starting DSE daemon dse
DSE daemon starting with Hadoop enabled (edit /etc/default/dse to disable)
                                                                         [ OK ]
ubuntu@ip-10-0-0-66:~$
ubuntu@ip-10-0-0-66:~$
ubuntu@ip-10-0-0-66:~$
ubuntu@ip-10-0-0-66:~$ nodetool status
Datacenter: Analytics
=====================
Status=Up/Down
|/ State=Normal/Leaving/Joining/Moving
--  Address    Load       Owns (effective)  Host ID                               Token                                    Rack
UN  127.0.0.1  41.3 KB    100.0%            64c802ee-82e6-4d71-be16-dde51b8634cc  -5715344875781065786                     rack1
ubuntu@ip-10-0-0-66:~$
ubuntu@ip-10-0-0-66:~$



sudo vi /etc/dse/cassandra/cassandra.yaml
listen_address : <private ip>
rpc_address : <private ip>
seeds : <all or some of private ips in cassandra cluster>

read_request_timeout_in_ms 
=========================================================

/etc/dse/cassandra/cassandra.yaml

# Frame size for thrift (maximum message length).
#thrift_framed_transport_size_in_mb: 15
thrift_framed_transport_size_in_mb: 100
=====================================================

sudo reboot

sudo dse cassandra -k    /////////// DONT USE -k option 

 dse hive --service hiveserver2

dse spark-sql-thriftserver start --hiveconf hive.server2.thrift.port=10001

dse spark-sql-thriftserver start --hiveconf hive.server2.thrift.port=10001 --hiveconf hive.server2.inputformat.thrift_framesize

job.getConfiguration().set(InputFormat.THRIFT_FRAMESIZE, size);


dse start-spark-sql-thriftserver --executor-memory 5G  --total-executor-cores 9




 

54.82.243.167


vi /var/log/cassandra/output.log





======================================================

Using Scala version 2.10.5 (Java HotSpot(TM) 64-Bit Server VM, Java 1.7.0_80)
Type in expressions to have them evaluated.
Type :help for more information.
Creating SparkContext...
Initializing SparkContext with MASTER: spark://10.0.0.70:7077
WARN  2016-06-14 10:18:51,052 org.spark-project.jetty.util.component.AbstractLifeCycle: FAILED SelectChannelConnector@0.0.0.0:4040: java.net.BindException: Address already in use
java.net.BindException: Address already in use





[error] {file:/data1/inventiv/poc/}default-661845/*:update: sbt.ResolveException: unresolved dependency: org.apache.spark#spark-core;1.4.4: not found
[error] unresolved dependency: org.apache.spark#spark-sql;1.4.4: not found
[error] unresolved dependency: com.datastax.spark#spark-cassandra-connector;1.4.0: not found



  "org.apache.spark" %% "spark-core" % "1.3.1" % "provided",
  "org.apache.spark" %% "spark-sql" % "1.3.1",
  "org.apache.spark" %% "spark-hive" % "1.3.1",
  "org.apache.spark" %% "spark-streaming" % "1.3.1",
  "org.apache.spark" %% "spark-streaming-kafka" % "1.3.1",
  "org.apache.spark" %% "spark-streaming-flume" % "1.3.1",
  "org.apache.spark" %% "spark-mllib" % "1.3.1",
  "org.apache.commons" % "commons-lang3" % "3.0",
  "org.eclipse.jetty"  % "jetty-client" % "8.1.14.v20131031",
  "com.typesafe.play" % "play-json_2.10" % "2.2.1",
  "com.fasterxml.jackson.core" % "jackson-databind" % "2.3.3",
  "com.fasterxml.jackson.module" % "jackson-module-scala_2.10" % "2.3.3",
  "org.elasticsearch" % "elasticsearch-hadoop-mr" % "2.0.0.RC1",
  "net.sf.opencsv" % "opencsv" % "2.0",
  "com.twitter.elephantbird" % "elephant-bird" % "4.5",
  "com.twitter.elephantbird" % "elephant-bird-core" % "4.5",
  "com.hadoop.gplcompression" % "hadoop-lzo" % "0.4.17",
  "mysql" % "mysql-connector-java" % "5.1.31",
  "com.datastax.spark" %% "spark-cassandra-connector" % "1.0.0-rc5",
  "com.datastax.spark" %% "spark-cassandra-connector-java" % "1.0.0-rc5",
  "com.github.scopt" %% "scopt" % "3.2.0",
  "org.scalatest" %% "scalatest" % "2.2.1" % "test",
  "com.holdenkarau" %% "spark-testing-base" % "0.0.1" % "test"
  
  
  
  [warn]  ::::::::::::::::::::::::::::::::::::::::::::::
[error] {file:/data1/inventiv/poc/}default-661845/*:update: sbt.ResolveException: unresolved dependency: org.apache.hadoop#hadoop-yarn-common;1.0.4: not found
[error] unresolved dependency: org.apache.hadoop#hadoop-yarn-client;1.0.4: not found
[error] unresolved dependency: org.apache.hadoop#hadoop-yarn-api;1.0.4: not found
[error] download failed: org.eclipse.jetty.orbit#javax.servlet;3.0.0.v201112011016!javax.servlet.orbit
[error] Total time: 33 s, completed Jun 14, 2016 10:46:52 AM


[error] {file:/data1/inventiv/poc/}default-661845/*:update: sbt.ResolveException: unresolved dependency: org.apache.hadoop#hadoop-client_2.10;2.6.0: not found
[error] unresolved dependency: org.apache.hadoop#hadoop-hdfs_2.10;2.6.0: not found
[error] download failed: org.eclipse.jetty.orbit#javax.servlet;3.0.0.v201112011016!javax.servlet.orbit
[error] Total time: 13 s, completed Jun 14, 2016 10:51:21 AM





-    "net.databinder" % "unfiltered-filter_2.9.3" % "0.6.7"
+    "org.eclipse.jetty.orbit" % "javax.servlet" % "3.0.0.v201112011016"
artifacts (Artifact("javax.servlet", "jar", "jar")),
+    "org.eclipse.jetty" % "jetty-webapp" % "8.1.4.v20120524"

libraryDependencies += "net.databinder" % "unfiltered-filter" % "0.6.7"
libraryDependencies += "org.eclipse.jetty.orbit" % "javax.servlet" % "3.0.0.v201112011016"
libraryDependencies += "org.eclipse.jetty" % "jetty-webapp" % "8.1.4.v20120524"



 val unfilteredVersion = "0.7.0"
  val stringtemplateVersion = "3.2.1"
  lazy val libraryDeps = Def.setting { Seq(
libraryDependencies += "net.databinder" %% "unfiltered-netty-server" % ""0.7.0""
libraryDependencies += "org.antlr" % "stringtemplate" % "3.2.1"
  )}
  
  
/data1/inventiv/poc/target/scala-2.10/simple-project_2.10-1.0.jar


:: retrieving :: org.apache.spark#spark-submit-parent
        confs: [default]
Exception in thread "main" java.lang.ExceptionInInitializerError

===============================================================


ubuntu@ip-10-0-0-70:/data2/cassandra/data/system$ sudo rm -rf compactions_in_progress-55080ab05d9c388690a4acb25fe1f77b
ubuntu@ip-10-0-0-70:/data2/cassandra/data/system$ pwd
/data2/cassandra/data/system
ubuntu@ip-10-0-0-70:/data2/cassandra/data/system$
ubuntu@ip-10-0-0-70:/data2/cassandra/data/system$
ubuntu@ip-10-0-0-70:/data2/cassandra/data/system$
ubuntu@ip-10-0-0-70:/data2/cassandra/data/system$ sudo service cassandra start
cassandra: unrecognized service
ubuntu@ip-10-0-0-70:/data2/cassandra/data/system$ sudo service dse start
 * Starting DSE daemon dse
DSE daemon starting with Hadoop enabled (edit /etc/default/dse to disable)
DSE daemon starting with Spark enabled (edit /etc/default/dse to disable)
                                                                                                                                                    [ OK ]
ubuntu@ip-10-0-0-70:/data2/cassandra/data/system$ sudo service dse status
 * dse is running
ubuntu@ip-10-0-0-70:/data2/cassandra/data/system$



ubuntu@ip-10-0-0-70:/var/log/cassandra$ sudo hostname ec2-54-165-118-6.compute-1.amazonaws.com
ubuntu@ip-10-0-0-70:/var/log/cassandra$ hostname
ec2-54-165-118-6.compute-1.amazonaws.com
ubuntu@ip-10-0-0-70:/var/log/cassandra$




/var/log/cassandra



tail -f /var/log/cassandra/system.log

==================================================


 sudo service opscenterd restart
===============================================

sudo vi /etc/dse/cassandra/cassandra-env.sh

HEAP_SIZE set to 12 GB


===============================================

# This is a base directory for Spark Worker work files. The actual files will be placed under
# worker-0/, worker-1/, ... sub-directories - each for a single worker instance.
export SPARK_WORKER_DIR="/var/lib/spark/worker"

export SPARK_LOCAL_DIRS="/var/lib/spark/rdd"

# This is a base directory for Spark Worker logs. The actual log files will be placed under
# worker-0/, worker-1/, ... sub-directories - each for a single worker instance.
export SPARK_WORKER_LOG_DIR="/var/log/spark/worker"

 
 ubuntu@ip-10-0-0-235:/$ sudo ls -ld /etc/dse/spark/spark-env.sh
-rwxr-xr-x 1 cassandra cassandra 6113 Oct 22  2015 /etc/dse/spark/spark-env.sh
ubuntu@ip-10-0-0-235:/$

sudo vi /etc/dse/spark/spark-env.sh

#export SPARK_WORKER_DIR="/var/lib/spark/worker"
export SPARK_WORKER_DIR="/data3/SPARK_WORKER_DIR/spark/worker"

#export SPARK_LOCAL_DIRS="/var/lib/spark/rdd"
export SPARK_LOCAL_DIRS="/data3/SPARK_LOCAL_DIRS/spark/rdd"

#export SPARK_WORKER_LOG_DIR="/var/log/spark/worker"
export SPARK_WORKER_LOG_DIR="/data3/SPARK_WORKER_LOG_DIR/spark/worker"



/var/log/spark/worker -> /data3/SPARK_WORKER_DIR/spark/worker
/var/lib/spark/rdd    -> /data3/SPARK_LOCAL_DIRS/spark/rdd
/var/lib/spark/worker -> /data3/SPARK_WORKER_LOG_DIR/spark/worker
 
 sudo mkdir -p /data3/SPARK_WORKER_DIR/spark/worker
 sudo mkdir -p /data3/SPARK_LOCAL_DIRS/spark/rdd
 sudo mkdir -p /data3/SPARK_WORKER_LOG_DIR/spark/worker
 
 sudo chown -R cassandra:cassandra /data3/SPARK_WORKER_DIR/
 sudo chown -R cassandra:cassandra /data3/SPARK_LOCAL_DIRS/
 sudo chown -R cassandra:cassandra /data3/SPARK_WORKER_LOG_DIR/


---------------

DRIVER MEMORY 
sudo vi /etc/dse/spark/spark-env.sh

# The amount of memory used by Spark Driver program
#export SPARK_DRIVER_MEMORY="512M"
#export SPARK_DRIVER_MEMORY="2048M"
export SPARK_DRIVER_MEMORY="6144M"


 
 =================
Worker temp files 
 ubuntu@ip-10-0-0-235:/var/lib/spark/rdd$ pwd
/var/lib/spark/rdd
ubuntu@ip-10-0-0-235:/var/lib/spark/rdd$

 
 ==============
 
 spark.kryoserializer.buffer.max
 
 Serialization trace:
name (org.apache.spark.sql.types.StructField)
fields (org.apache.spark.sql.types.StructType)
schema (org.apache.spark.sql.catalyst.expressions.GenericRowWithSchema). To avoid this, increase spark.kryoserializer.buffer.max value.

spark.kryoserializer.buffer.max 

sudo vi /etc/dse/spark/dse-spark-env.sh

#export SPARK_DAEMON_MEMORY=256M
#export SPARK_DAEMON_MEMORY=2048M
#export SPARK_DAEMON_MEMORY=6144M
export SPARK_DAEMON_MEMORY=12288M



 
 =================================
 
JVM_OPTS="$env:JVM_OPTS -XX:+UseG1GC"
JVM_OPTS="$env:JVM_OPTS -XX:G1RSetUpdatingPauseTimePercent=5"
MAX_HEAP_SIZE



dse start-spark-sql-thriftserver --executor-memory 5G  --total-executor-cores 15
dse start-spark-sql-thriftserver --executor-memory 2G  --total-executor-cores 6
dse start-spark-sql-thriftserver  --executor-memory 5G  --total-executor-cores 9
dse start-spark-sql-thriftserver  --executor-memory 5G  --total-executor-cores 6 --driver-memory 8G
dse start-spark-sql-thriftserver  --executor-memory 2G  --total-executor-cores 6 --driver-memory 12G
dse start-spark-sql-thriftserver  --executor-memory 2G  --total-executor-cores 6 --driver-memory 6G
dse start-spark-sql-thriftserver  --executor-memory 2G  --total-executor-cores 6 --driver-memory 4G
dse start-spark-sql-thriftserver  --executor-memory 5G  --total-executor-cores 6 --driver-memory 4G
dse start-spark-sql-thriftserver  --executor-memory 8G  --total-executor-cores 6 --driver-memory 4G
dse start-spark-sql-thriftserver  --executor-memory 8G  --total-executor-cores 6 --driver-memory 4G
dse start-spark-sql-thriftserver  --executor-memory 512M  --total-executor-cores 6 --driver-memory 8G
dse start-spark-sql-thriftserver  --executor-memory 512M  --total-executor-cores 6 --driver-memory 20G
dse start-spark-sql-thriftserver  --executor-memory 6G  --num-executors 48
dse start-spark-sql-thriftserver  --executor-memory 20G  --num-executors 48 --verbose
dse start-spark-sql-thriftserver  --executor-memory 20G  --num-executors 9 --verbose
dse start-spark-sql-thriftserver  --executor-memory 40G  --num-executors 6 --verbose
dse start-spark-sql-thriftserver  --executor-memory 35G  --num-executors 6 --verbose
dse start-spark-sql-thriftserver  --executor-memory 10G  --num-executors 6 --hiveconf spark.driver.maxResultSize=3G --verbose
dse start-spark-sql-thriftserver  --executor-memory 2G  --num-executors 6 --hiveconf spark.driver.maxResultSize=3G --verbose
dse start-spark-sql-thriftserver  --executor-memory 1G  --num-executors 6 --hiveconf spark.driver.maxResultSize=1G --verbose

dse start-spark-sql-thriftserver --hiveconf spark.kryoserializer.buffer.max.mb=256 --verbose

 dse start-spark-sql-thriftserver --hiveconf spark.kryoserializer.buffer.max=2000M --verbose  
 
dse start-spark-sql-thriftserver --hiveconf spark.kryoserializer.buffer.mb=2000M --verbose   

 
spark.executor.extraJavaOptions=-XX:+PrintGCDetails -XX:+PrintGCTimeStamps -XX:MaxDirectMemorySize=1024M


dse start-spark-sql-thriftserver --hiveconf spark.kryoserializer.buffer.max=2000M --verbose  
 
 
WORKING ------------- WORKING
 
dse start-spark-sql-thriftserver --executor-memory 18G --total-executor-cores 6 --hiveconf spark.kryoserializer.buffer.max=512M

ERROR 2016-06-27 19:51:01 org.apache.spark.scheduler.TaskSetManager: Total size of serialized results of 140 tasks (1179.1 MB) is bigger than spark.driver.maxResultSize (1024.0 MB)

export SPARK_DAEMON_MEMORY=12288M
and
spark.driver.maxResultSize=2048M  ( specifying this parameter value in ODBC driver doesn't help. pass it )

dse spark-sql-thriftserver start --executor-memory 18G --total-executor-cores 18 --hiveconf spark.kryoserializer.buffer.max=512M --hiveconf spark.driver.maxResultSize=2048M


 
 
 
 
 export LOCAL_SPARK_EXECUTOR_OPTS="$LOCAL_SPARK_EXECUTOR_OPTS -Ddse.client.configuration.impl=com.datastax.bdp.transport.client.HadoopBasedClientConfiguration -XX:MaxDirectMemorySize=2048M"

 
 
 
  org.apache.spark.HeartbeatReceiver: Removing executor 2 with no recent heartbeats: 152832 ms exceeds timeout 120000 ms

 
 












WARN  2016-06-27 17:40:20 org.apache.spark.network.server.TransportChannelHandler: Exception in connection from /10.0.0.236:42832
java.lang.OutOfMemoryError: Java heap space
        at java.nio.HeapByteBuffer.<init>(HeapByteBuffer.java:57) ~[na:1.8.0_91]
        at java.nio.ByteBuffer.allocate(ByteBuffer.java:335) ~[na:1.8.0_91]
        at org.apache.spark.network.BlockTransferService$$anon$1.onBlockFetchSuccess(BlockTransferService.scala:95) ~[spark-core_2.10-1.4.1.3.jar:1.4.1.3]
        at org.apache.spark.network.shuffle.RetryingBlockFetcher$RetryingBlockFetchListener.onBlockFetchSuccess(RetryingBlockFetcher.java:206) ~[spark-network-shuffle_2.10-1.4.1.3.jar:1.4.1.3]
        at org.apache.spark.network.shuffle.OneForOneBlockFetcher$ChunkCallback.onSuccess(OneForOneBlockFetcher.java:71) ~[spark-network-shuffle_2.10-1.4.1.3.jar:1.4.1.3]
        at org.apache.spark.network.client.TransportResponseHandler.handle(TransportResponseHandler.java:130) ~[spark-network-common_2.10-1.4.1.3.jar:1.4.1.3]
        at org.apache.spark.network.server.TransportChannelHandler.channelRead0(TransportChannelHandler.java:103) ~[spark-network-common_2.10-1.4.1.3.jar:1.4.1.3]

		
		
ubuntu@ip-10-0-0-237:~$ dsetool setjt 10.0.0.237


ubuntu@ip-10-0-0-235:/etc/dse/spark$ dse client-tool spark master-address
spark://10.0.0.237:7077


		
		
		
Enable R 		
Github
Comparison times of data 



install.packages(c('devtools','curl'))


http://stackoverflow.com/questions/10476713/how-to-upgrade-r-in-ubuntu
 sudo vi /etc/apt/sources.list
 Append below line
 deb http://cran.cnr.berkeley.edu/bin/linux/ubuntu/ trsusty/
 
gpg --keyserver keyserver.ubuntu.com --recv-key E084DAB9
gpg -a --export E084DAB9 | sudo apt-key add -
sudo apt-get update 
sudo apt-get install r-base

sudo R
install.packages("devtools")

ERROR: dependencies ‘httr’, ‘git2r’ are not available for package ‘devtools’
sudo apt-get -y build-dep libcurl4-gnutls-dev
sudo apt-get -y install libcurl4-gnutls-dev

install.packages("devtools")
install.packages("rJava")
library(devtools)
install_github("amplab-extras/SparkR-pkg", subdir="pkg")


git clone https://github.com/amplab-extras/SparkR-pkg
cd SparkR-pkg ;
 SPARK_HADOOP_VERSION="2.0.0-mr1-cdh4.4.0" ./install-dev.sh ;
 # inject sparkr library into R libPath
 echo ".libPaths(c(\"`pwd`/lib\", .libPaths()))" >> ~/.Rprofile
 
 
 ---------------------------------------------
 PRESTO Installation
 
https://prestodb.io/docs/current/installation/deployment.html 
 
 ubuntu@ip-10-0-0-109:~$ cd presto-server-0.149/
ubuntu@ip-10-0-0-109:~/presto-server-0.149$ ls
bin  lib  NOTICE  plugin  README.txt
ubuntu@ip-10-0-0-109:~/presto-server-0.149$
ubuntu@ip-10-0-0-109:~/presto-server-0.149$
ubuntu@ip-10-0-0-109:~/presto-server-0.149$ mkdir etc
ubuntu@ip-10-0-0-109:~/presto-server-0.149$ ls
bin  etc  lib  NOTICE  plugin  README.txt
ubuntu@ip-10-0-0-109:~/presto-server-0.149$





-----------------------------------------------------



DataStax Auto-Clustering AMI 2.6.3-1404-pv - ami-df14a1b4
 
Launch a DataStax Enterprise or DataStax Community cluster (https://github.com/riptano/ComboAMI).
 
Root Device Type: instance-store Virtualization type: paravirtual




-------------------------------------------------------

https://www.progress.com/blogs/spark-salesforce-connector-tutorial-using-jdbc

Download PROGRESS_DATADIRECT_JDBC_SF_ALL.jar from progress software website
Install it using below command ( http://media.datadirect.com/download/docs/jdbc/jdbcig/help.html#page/jdbcconnectinstall%2Fcommand-line-installation.html%23wwID0EWBFK )
java -jar PROGRESS_DATADIRECT_CONNECT_JDBC_5.1.4.jar -i console

Start shell using sforce.jar 
ubuntu@ip-10-0-0-247:~$ dse spark --jars /home/ubuntu/Progress/DataDirect/Connect_for_JDBC_51/lib/sforce.jar



 val sqlContext = new org.apache.spark.sql.SQLContext(sc)




























ubuntu@ip-10-0-0-21:~$ sudo service opscenterd status
 * Cassandra cluster manager opscenterd is running                              
 ubuntu@ip-10-0-0-21:~$ sudo service opscenterd stop
ubuntu@ip-10-0-0-21:~$ sudo service opscenterd start
ubuntu@ip-10-0-0-21:~$ sudo service opscenterd status
 * Cassandra cluster manager opscenterd is running                              
 ubuntu@ip-10-0-0-21:~$

 
 
 
 cqlsh 10.0.0.247 -u cassandra -p cassandra
 
 
 
 
 val dataframe_salesforce = sqlContext.read.format("jdbc").option("url","jdbc:datadirect:sforce://login.salesforce.com;").option("driver","com.ddtek.jdbc.sforce.SForceDriver").option("dbtable","SFORCE.account").option("user","abc").option("password","123").option("securitytoken","xyz").load()