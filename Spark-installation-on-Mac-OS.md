# Install Apache Spark on Mac OS

## **Spark Introduction:**

* Apache Spark is an open-source framework that processes large volumes of stream data from multiple sources. 
* Spark is used in distributed computing with machine learning applications, data analytics, and graph-parallel processing. 
* The main feature of Spark is its in-memory cluster computing that increases the processing speed of an application.

This guide will show you how to install Apache Spark on Windows and test the installation.

Please follow that [Mac Prerequisite document](https://github.com/sowantharajan/bigdata_infra_setup/wiki/Prerequisite-for-Mac-OS) if you don’t have JAVA or Homebrew or xcode-select in your machine.

## **STEP 1: Install Scala**

To install Scala through command line, enter and run the following command in the Terminal:

`$ brew install scala`

Below is the outcome after executing above command

_`apples-MBP:~ Adam$ brew install scala`_
_`Updating Homebrew...`_
_`==> Auto-updated Homebrew!`_
_`Updated 1 tap (homebrew/core).`_
_`==> Updated Formulae`_
_`grafana                    idris                      passenger`_
  
_`==> Using the sandbox`_
_`==> Downloading https://downloads.lightbend.com/scala/2.12.3/scala-2.12.3.tgz`_
_`######################################################################## 100.0%`_
_`==> Downloading https://raw.githubusercontent.com/scala/scala-tool-support/0a217`_
_`######################################################################## 100.0%`_
_`==> Caveats`_
_`To use with IntelliJ, set the Scala home to:`_
  _`/usr/local/opt/scala/idea`_
  
_`Bash completion has been installed to:`_
  _`/usr/local/etc/bash_completion.d`_
_`==> Summary`_
_`? /usr/local/Cellar/scala/2.12.3: 44 files, 20.1MB, built in 1 minute 1 second`_

## **STEP 2: Install Spark**

To install Apache Spark through command line, enter and run the following command in the Terminal:

`$ brew install apache-spark`

Below is the outcome after executing above command

_`apples-MBP:~ Adam$ brew install apache-spark`_
_`==> Using the sandbox`_
_`==> Downloading https://www.apache.org/dyn/closer.lua?path=spark/spark-2.2.0/spa`_
_`==> Best Mirror http://www-eu.apache.org/dist/spark/spark-2.2.0/spark-2.2.0-bin-`_
_`######################################################################## 100.0%`_
_`? /usr/local/Cellar/apache-spark/3.1.2: 1,318 files, 221.5MB, built in 12 minutes 8 seconds`_

## **STEP 3: Verifying installation**

To verify if the installation is successful, run the spark using the following command in Terminal:

**_`$ spark-shell`_**

_`apples-MBP:~ Adam$ spark-shell`_
_`Using Spark's default log4j profile: org/apache/spark/log4j-defaults.properties`_
_`Setting default log level to "WARN".`_
_`To adjust logging level use sc.setLogLevel(newLevel). For SparkR, use setLogLevel(newLevel).`_
_`21/09/24 21:52:51 WARN NativeCodeLoader: Unable to load native-hadoop library for your platform... using builtin-java classes where applicable`_
_`21/09/24 21:52:58 WARN ObjectStore: Version information not found in metastore. hive.metastore.schema.verification is not enabled so recording the schema version 1.2.0`_
_`21/09/24 21:52:58 WARN ObjectStore: Failed to get database default, returning NoSuchObjectException`_
_`21/09/24 21:52:59 WARN ObjectStore: Failed to get database global_temp, returning NoSuchObjectException`_
_`Spark context Web UI available at http://192.168.1.101:4040`_
_`Spark context available as 'sc' (master = local[*], app id = local-1501604572582).`_
_`Spark session available as 'spark'.`_
_`Welcome to`_
      _`__              __`_
     _`/ _/_  _ __/ /_`_
    _`\ \/ _ \/ _ `/ _/  '_/`_
   _`/_/ ._/\,// //\\   version 2.2.0`_
      _`/_/`_
         
_`Using Scala version 2.12.8 (Java HotSpot(TM) 64-Bit Server VM, Java 1.8.0_144)`_
_`Type in expressions to have them evaluated.`_
_`Type :help for more information.`_
  
_`scala>`_

We have successfully installed Apache Spark on Mac OS.

Finally, the Spark logo appears, and the prompt displays the Scala shell.

![Spark Scala shell](https://github.com/sowantharajan/bigdata_infra_setup/blob/main/images/spark_1.png)

Run below command to check the execution which will return the string “Hello World”

**`val s = "hello world"`**

![Spark Scala helloworld](https://github.com/sowantharajan/bigdata_infra_setup/blob/main/images/spark_2.png)

Just try it in your browser
1. Open a web browser and navigate to **http://localhost:4040/**
2. You can replace **localhost** with the name of your system.
3. You should see an Apache Spark shell Web UI. The example below shows the Executors page.

![Spark UI](https://github.com/sowantharajan/bigdata_infra_setup/blob/main/images/spark_3.png) 

You can download Apache Spark from official website manually like Kafka setup and follow those instructions instead of Homebrew commands.

## **Conclusion:**

That is all for installing Apache Spark on Mac. We will see the real use cases of the Apache Spark in our demo session on 4th Oct, 2021.
