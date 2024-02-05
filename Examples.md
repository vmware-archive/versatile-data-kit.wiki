
Examples use cases solved with Versatile Data Kit: 

# Data Engineering

- [[Hello World Data Job|First-Data-Job]]

## Ingestion examples

### Ingestion using Flow API (Alpha)

> Simple Flow-based API where you can ingest using only configuration. It's an alpha so it's not stable, yet.

- [VDK Ingest Tutorial Notebook](https://bit.ly/vdk-ingest)

### Ingestion using Python Ingester send APIs

> This is a more "low" level and advanced API but provides more power

- [[Ingesting data from REST API into Database]]
- [[Ingesting data from DB into Database]]
- [[Ingesting data from S3 into Database]]
- [[Ingesting local CSV file into Database]]
- [Incremental ingestion using Job Properties](https://github.com/vmware/versatile-data-kit/blob/main/examples/incremental-ingest-from-db-example/README.md)
- [[Ingesting data from a authenticated REST API using Job Secrets]]


## Data processing examples 
- [Data Modeling Guide: Treating Data as a Product](https://github.com/vmware/versatile-data-kit/wiki/Data-Modeling-Guide:-Treating-Data-as-a-Product)
- [[Processing data using SQL and local database]]
- [Processing data using Kimball warehousing templates and a Big Data database (Presto/Trino)](https://github.com/vmware/versatile-data-kit/wiki/SQL-Data-Processing-templates-examples)


## Job development: debugging and testing 
- [[Debug Data Job in IDE|example-using-debugger]]
- [Testing VDK Jobs with Pytest](https://github.com/vmware/versatile-data-kit/wiki/Test-VDK-Data-Jobs-with-pytest)

<br>


### ➡️ Next Section VDK SDK: [[SDK Key Concepts]]

<br>

## Deployment examples 
- [[Scheduling a Data Job for automatic execution]]
- [Deploying using different python versions](https://github.com/vmware/versatile-data-kit/tree/main/examples/supported-python-versions-example/multiple-python-version-usage)

## Orchestration examples
- [Using DAGs to orchestrate Data Jobs](https://github.com/vmware/versatile-data-kit/wiki/Using-VDK-DAGs-to-orchestrate-data-jobs)
- [Using DAGs to orchestrate Data Jobs with arguments](https://github.com/vmware/versatile-data-kit/wiki/Using-DAGs-to-orchestrate-Data-Jobs-with-arguments)
- [Workflow of Data Jobs using Airflow](https://github.com/vmware/versatile-data-kit/tree/main/examples/airflow-example)
<!-- - Troubleshoot Data Job bugs with data and code lineage (not ready - todo)-->

## Job Operations

- [Installation and Getting Started with Operations UI](https://youtu.be/DLRGCCGUp0U?t=111)
- [VDK Operations User Interface Walkthrough](https://www.youtube.com/watch?v=9BkAOSvXuUg)
- [[Using Data Job Properties vs Secrets]]

## Scenarios 

- [Ingest, process, and publish using VDK & Streamlit Vincent Van Gogh's paintings](https://github.com/vmware/versatile-data-kit/tree/main/examples/online-exhibition)
- [Ingest, process, and publish using VDK & Streamlit American states life expectancy](https://github.com/vmware/versatile-data-kit/tree/main/examples/life-expectancy)
- [Ingest, process, and publish using VDK & Streamlit analysis of relationship between Natural Gas prices and the temperature](https://github.com/vmware/versatile-data-kit/tree/main/examples/energy)

## Jupyter tutorials
- [[Create a Data Job through the Jupyter UI]]
- [[Develop a Data Job through the Jupyter UI]]
- [[Deploy Data Job through the Jupyter UI]]
- [[Convert Data Job to Jupyter Notebook]]

## Infrastructure operators 

- [Install VDK Control Service with custom SDK](https://github.com/vmware/versatile-data-kit/wiki/Install-VDK-Control-Service-with-custom-SDK)
- [Data anonymization ingestion plugin](https://github.com/vmware/versatile-data-kit/tree/main/examples/ingest-and-anonymize-plugin)
- [Supported Python Versions - Control Service Setup](https://github.com/vmware/versatile-data-kit/tree/main/examples/supported-python-versions-example/control-service-setup)
- [[Configuring Hashicorp Vault Instance for storing Secrets]]

_The source code for the examples can be found in git at https://github.com/vmware/versatile-data-kit/tree/main/examples_


<br>

### ➡️ Next Section Control Service: [[Python Dependencies]]