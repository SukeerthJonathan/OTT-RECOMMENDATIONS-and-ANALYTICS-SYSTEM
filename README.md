# OTT Recommendation & Analytics System

## Project Overview
The OTT Recommendation & Analytics System is an end-to-end Data Engineering capstone project designed to analyze and derive insights from multiple OTT platforms such as Netflix, Amazon Prime, and Disney+.

The project focuses on building scalable data pipelines to ingest, clean, transform, analyze, and visualize OTT content metadata. It demonstrates real-world data engineering concepts including batch processing, streaming concepts, data warehousing, and BI reporting.

---

## Problem Statement
OTT platforms generate large volumes of heterogeneous data such as content metadata, ratings, maturity classifications, regional availability, and awards information.  
This data is often inconsistent, incomplete, and stored in different formats across platforms.

Without a proper data engineering pipeline:
- Cross-platform analysis becomes difficult
- Business insights cannot be generated efficiently
- Reporting and analytics are slow and unstructured

This project addresses these challenges by designing a structured data engineering architecture for OTT analytics.

---

## Project Objectives
- Ingest OTT data from multiple sources
- Clean and standardize inconsistent metadata
- Implement batch and streaming data processing
- Store curated datasets in a data warehouse
- Perform analytics using Spark SQL and Hive
- Generate business insights through Power BI dashboards

---

## Datasets Used
- Netflix Dataset  
  Contains content metadata such as title, type, release year, country, duration, rating, and description.

- Amazon Prime Dataset  
  Contains movie metadata including title, language, runtime, maturity rating, release year, and description.  
  (Original dataset had no headers and was manually mapped.)

- Disney+ Dataset  
  Contains detailed movie metadata such as director, awards, IMDb ratings, votes, runtime, language, and country.

---

## Tech Stack
- Apache Spark (PySpark, Spark SQL, RDDs)
- Apache Hive (Data Warehouse & Analytics)
- Apache NiFi (Data Ingestion)
- Apache Kafka (Streaming – conceptual/demo)
- HDFS / DBFS (Storage)
- Airflow (Workflow orchestration – conceptual)
- Databricks Community Edition
- CloudxLab Hive Playground
- Power BI (Reporting & Dashboards)

---

## Architecture Overview
The project follows a 5-Tier Data Engineering Architecture:

1. Source Layer  
   OTT platforms, live servers, metadata services

2. Data Ingestion Layer  
   Apache NiFi, Kafka, socket-based ingestion

3. Storage Layer  
   HDFS / DBFS, Hive Data Warehouse

4. Processing & Analytics Layer  
   PySpark (RDD & DataFrame), Spark SQL, HiveQL, Spark Streaming

5. BI & Reporting Layer  
   Power BI dashboards and reports

---

## Data Cleaning & Transformation
- Handled missing and invalid values
- Standardized maturity ratings across platforms
- Parsed runtime into numeric minutes
- Split multi-value fields such as country and genre
- Extracted award counts from text fields
- Created derived columns for analytics

---

## Analytics & Use Cases
- Platform-wise movie count comparison
- Country-wise TV show distribution
- Latest movie release by country
- Disney awards analysis by year and director
- Maturity rating distribution in Amazon Prime
- Language-wise content insights

---

## Streaming & Automation
- Implemented basic Spark Structured Streaming demo
- Kafka and NiFi included to simulate real-time ingestion
- Airflow included conceptually for workflow orchestration

---

## Power BI Reporting
Power BI dashboards were created to visualize:
- OTT content distribution
- Regional and maturity rating insights
- Awards and release trends
- Platform comparison analytics

---

## Folder Structure
OTT-Recommendation-Analytics-System/
│
├── README.md
│
├── ppt/
│   └── OTT_Recommendation_Analytics_Presentation.pptx
│
├── source_data/
│   ├── netflix_titles.csv
│   ├── amazon_prime_titles.csv
│   └── disney_plus_titles.csv
│
├── processing/
│   ├── spark_sql/
│   │   ├── netflix_queries.sql
│   │   ├── disney_awards.sql
│   │   └── prime_maturity_rating.sql
│   │
│   ├── pyspark/
│   │   ├── dataframe_processing.ipynb
│   │   ├── rdd_processing.ipynb
│   │   └── etl_pipeline.py
│   │
│   ├── hive/
│   │   └── hive_queries.sql
│   │
│   ├── streaming/
│   │   └── spark_streaming_demo.py
│   │
│   └── screenshots/
│       ├── spark_sql_output.png
│       ├── powerbi_dashboard.png
│       └── architecture_diagram.png
│
└── powerbi/
    └── OTT_Dashboard.pbix

---

## Team & Credits

### Scrum Master / Project Guide
Venkata Satyanarayana Billa

### Project Team (Data Engineers)
- Sukeerth Jonathan Arava
- Maneesha Guduru
- Gudala Lakshmi Manaswini
- Chandini Gollapalli
- Guntuku Rishitha

---

## Future Enhancements
- Integration of real-time OTT APIs
- Machine learning–based recommendation engine
- Fully automated pipelines using Airflow
- Advanced real-time dashboards
- Cloud-scale deployment on managed clusters

---

## Conclusion
This project demonstrates a complete data engineering lifecycle for OTT analytics, combining ingestion, storage, processing, analytics, and reporting using industry-relevant tools. It provides a strong foundation for scalable OTT intelligence systems.
