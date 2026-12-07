# CS4074 · Big Data Analytics

Coursework for **CS4074 Big Data Analytics** at **Effat University**, Department of Computer Science.

The labs build up the Hadoop and Spark stack hands-on: installing Hadoop and working with HDFS, block storage and replication, writing MapReduce jobs with Hadoop Streaming in Python, and building end-to-end PySpark pipelines with the DataFrame API, Spark SQL, partitioning, caching and execution plans. The course project applies these tools to a distributed, adversarially tested heart-disease prediction pipeline with federated learning.

**Author:** Dana Al Mounayer

![Apache Hadoop](https://img.shields.io/badge/Apache%20Hadoop-HDFS%20%7C%20MapReduce-66CCFF?logo=apachehadoop&logoColor=black)
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-PySpark-E25A1C?logo=apachespark&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Kafka-Streaming-231F20?logo=apachekafka&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

## Repository structure

```
.
├── labs/          # Lab reports, one folder per lab
└── project/       # Course project: Resilient AI Pipeline for Heart Disease Prediction
```

## Labs

| # | Lab | Topics | Tools |
|---|-----|--------|-------|
| 1 | [Hadoop Setup and First HDFS Steps](labs/Lab1/) | Running Hadoop in a VM, the NameNode web UI, uploading files to HDFS, block size and replication in single-node mode | Hadoop 3.x, HDFS |
| 2 | [Exploring Hadoop and HDFS](labs/Lab2/) | HDFS file operations, blocks and replication, fault tolerance, cluster admin and health checks, storage design with Saudi open data | Hadoop 3.x, HDFS Web UI |
| 3 | [MapReduce Programming](labs/Lab3/) | The Map, Shuffle and Sort, Reduce pipeline, word count, analysing Saudi data, combiners and optimisation, YARN | Hadoop Streaming, Python |
| 4 | [MapReduce Revision and Practice](labs/Lab4/) | Choosing keys and values, mapper and reducer patterns, practice exercises | Hadoop Streaming, Python |
| 5 | [Programming with Apache Spark](labs/Lab5/) | SparkSession, ingesting the NYC Yellow Taxi data (about 3M rows) from HDFS, DataFrame API, Spark SQL, UDFs, partitioning, caching, execution plans | PySpark 3.5, HDFS |

Each lab folder holds the lab report and, for Labs 2 to 5, a document of screenshots from the run.

## Project: Resilient AI Pipeline for Heart Disease Prediction

**Heart disease prediction under adversarial big data conditions.** Team project with Sara Imran.

A Spark and Kafka-style streaming pipeline that simulates three hospitals holding partitions of the UCI Heart Disease dataset. Models are tested against sensor noise, label poisoning, missing values and feature drift, and a federated learning extension (FedAvg) trains across the hospitals without sharing raw patient data.

**Best result:** Logistic Regression, **84.85% baseline accuracy**. The federated model stays within **1.5%** of the centralised baseline.

See [`project/README.md`](project/README.md) for the pipeline, results and how to run it, and [`project/docs/Big_Data_Analytics_Report.pdf`](project/docs/Big_Data_Analytics_Report.pdf) for the full report.
