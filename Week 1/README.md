

# **Week 1: Foundations of Big Data (Framed Plan)**
Let’s frame **Week 1** in a way that balances *theory -> practice -> small deliverable*
### **Day 1–2: Understanding Big Data**

* **Concepts to learn:**

  * The **5 Vs** (Volume, Velocity, Variety, Veracity, Value).
  * Difference between **traditional RDBMS vs Big Data systems**.
  * Basics of **distributed computing**: nodes, cluster, master-worker, fault tolerance, replication.
* **Action:** Write a 1-page note (like your own definition of “What is Big Data & Why Hadoop/Spark?”). This helps retention and is useful in interviews.


### **Day 3–4: Hadoop & HDFS Basics**

* **Learn:**

  * Hadoop ecosystem overview (HDFS, YARN, MapReduce, Hive, Pig).
  * HDFS concepts: **block size, replication, namenode vs datanode**.
* **Hands-on:**

  * Install a Hadoop sandbox (e.g., **Cloudera Quickstart VM**, Hortonworks sandbox, or try **Google Cloud Dataproc free credits**).
  * Practice commands: upload a file to HDFS (`hdfs dfs -put`), list files (`hdfs dfs -ls`), read a file (`hdfs dfs -cat`).


### **Day 5: Hive Basics**

* **Learn:**

  * HiveQL (basically SQL for big data).
  * Tables: external vs managed.
* **Hands-on:**

  * Create a Hive table from a CSV.
  * Run basic queries: `SELECT COUNT(*)`, `GROUP BY`, `ORDER BY`.


### **Day 6–7: Mini Project**

* **Dataset:** Get a dataset larger than 1GB (e.g., **NYC Taxi data** or **Amazon product reviews**).
* **Steps:**

  1. Upload dataset to HDFS.
  2. Create Hive table on top of it.
  3. Run analytics queries (avg trip fare by month, top 10 most reviewed products, etc.).
* **Deliverable:**

  * Save screenshots/code snippets.
  * Write a short README with *Problem → Tools → Solution → Result*.


**By the end of Week 1:**

* You’ll know *what Big Data is, why Hadoop/HDFS/Hive exist, and how to actually run queries on multi-GB data*.
* You’ll have a **mini project** that looks resume-ready:
