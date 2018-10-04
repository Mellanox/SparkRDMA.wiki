[HiBench](https://github.com/intel-hadoop/HiBench) is a big data benchmark suite that can be used to evaluate different big data frameworks in terms of speed, throughput and system resource utilizations.  It contains a set of Hadoop, Spark and streaming workloads, including Sort, WordCount, TeraSort, Sleep, SQL, PageRank, Nutch indexing, Bayes, Kmeans, NWeight and enhanced DFSIO, etc.

## Experiment #1: TeraSort
1. Environment: 17 nodes with 2x Intel Xeon E5-2697 v3 @ 2.60GHz, 30 cores per Worker, 256GB RAM, non-flash storage (HDD), Mellanox ConnectX-4 network adapter with 100GbE RoCE fabric, connected with a Mellanox Spectrum switch
2. Apache hadoop-2.7.4 HDFS (1 namenode, 16 datanodes)
3. Spark-2.2 standalone 17 nodes 
4. [Setup HiBench](https://github.com/intel-hadoop/HiBench/blob/master/docs/build-hibench.md)
5. [Configure](https://github.com/intel-hadoop/HiBench/blob/master/docs/run-sparkbench.md)  Hadoop and Spark settings in HiBench `conf` directory
6. In `HiBench/conf/hibench.conf` set:
```
hibench.scale.profile bigdata
# Mapper number in hadoop, partition number in Spark
hibench.default.map.parallelism         1000

# Reducer nubmer in hadoop, shuffle partition number in Spark
hibench.default.shuffle.parallelism     15000
```
7. Set in `HiBench/conf/workloads/micro/terasort.conf`:
```
hibench.terasort.bigdata.datasize               1890000000
```
8. Run `HiBench/bin/workloads/micro/terasort/prepare/prepare.sh` and `HiBench/bin/workloads/micro/terasort/spark/run.sh`
9. Open `HiBench/report/hibench.report`:
```
Type               Date          Time      Input_data_size      Duration(s)          Throughput(bytes/s)  Throughput/node
ScalaSparkTerasort 2018-03-26    19:13:52  189000000000         79.931               2364539415            2364539415
```
10. Add to `HiBench/conf/spark.conf`:
```
spark.driver.extraClassPath /PATH/TO/spark-rdma-3.0-for-spark-SPARK_VERSION-jar-with-dependencies.jar
spark.executor.extraClassPath /PATH/TO/spark-rdma-3.0-for-spark-SPARK_VERSION-jar-with-dependencies.jar
spark.shuffle.manager org.apache.spark.shuffle.rdma.RdmaShuffleManager
spark.shuffle.compress false
spark.shuffle.spill.compress false
spark.broadcast.compress false
spark.broadcast.checksum false
spark.locality.wait 0
```
11. Run `HiBench/bin/workloads/micro/terasort/spark/run.sh`
12. Open `HiBench/report/hibench.report`:
```
Type               Date          Time      Input_data_size      Duration(s)          Throughput(bytes/s)  Throughput/node
ScalaSparkTerasort 2018-03-26    19:13:52  189000000000         79.931               2364539415            2364539415
ScalaSparkTerasort 2018-03-26    19:17:13  189000000000         52.166               3623049495            3623049495
```
13. Overall improvement:

![](https://user-images.githubusercontent.com/1121987/38248890-83097350-3752-11e8-8aba-5cc8ed89a9b2.png)

## Experiment #2: PageRank

1. Environment: 6 nodes with 2x Intel Xeon E5-2697 v3 @ 2.60GHz, 30 cores per Worker, 256GB RAM, non-flash storage (HDD), Mellanox ConnectX-4 network adapter with 100GbE RoCE fabric, connected with a Mellanox Spectrum switch
2. Apache hadoop-2.7.4 HDFS (1 namenode, 5 datanodes)
3. Spark-2.2 in YARN mode with 6 nodes
4. [Setup HiBench](https://github.com/intel-hadoop/HiBench/blob/master/docs/build-hibench.md)
5. [Configure](https://github.com/intel-hadoop/HiBench/blob/master/docs/run-sparkbench.md)  Hadoop and Spark settings in HiBench `conf` directory
```
spark.executor.memory  160g
hibench.yarn.executor.num     5
hibench.yarn.executor.cores   20
```
3. In `HiBench/conf/hibench.conf` set:
```
hibench.scale.profile gigantic
hibench.default.map.parallelism         8000
hibench.default.shuffle.parallelism     8000
spark.default.parallelism               15000
```
4.  Run `HiBench/bin/workloads/websearch/pagerank/prepare/prepare.sh` and `HiBench/bin/workloads/websearch/pagerank/spark/run.sh`
3. Open `HiBench/report/hibench.report`:
```
Type               Date          Time      Input_data_size      Duration(s)          Throughput(bytes/s)  Throughput/node
ScalaSparkPagerank 2018-10-03    15:07:28  19933175464          2184.023             9126815              1825363
ScalaSparkPagerank 2018-10-03    15:07:28  19933175464          1086.578             18344899             3668979
```
4. Overall improvement:

![Pagerank results](https://user-images.githubusercontent.com/1121987/44669579-ec058a80-aa28-11e8-8ecf-4a66134021e6.png)

