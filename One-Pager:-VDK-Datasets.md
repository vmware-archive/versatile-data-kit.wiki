# Overview

In the landscape of Gen AI and ML the creation and fine-tuning of datasets are critical yet complex tasks.
With the Versatile Data Kit (VDK), we propose an innovative solution that streamlines the dataset creation and management process, 
ensuring data integrity and providing transparency and traceability. 

Data platforms like HuggingFace offer a plethora of ready-to-use datasets, but there is a glaring gap in facilitating user-generated datasets. 
Users encounter multiple hurdles in creating and managing datasets that can come from diverse sources like traditional databases, streaming platforms, cloud storage, or REST APIs. VDK aims to simplify and streamline the ingestion process with a Data Source Ingestion feature.

# Personas
* Extension (Plugin) Developer . The developers building different data source plugins
* (Data) User - the user (data practitioner, engineer, scientist) using the plugins to create their own datasets
* Operator - this ingest would run in some infrastructure and need to be operated by IT or data teams or DevOps teams. It would need to scale and be robust and stable.


# Problem statement 

Maintaining training dataset integrity and ensuring traceability are key challenges that need addressing in modern ML flows.

Our thesis revolves around the premise that the primary challenges stem from 

* Complexity of Data Sources:
  * Data comes in various formats (e.g., structured, unstructured, semi-structured) from different sources, making it challenging to standardize and integrate.
  * Without standardized processes for data, the resulting datasets can be inconsistent, incomplete, or inaccurate.
  * The continuous evolution of data sources (like social media platforms or IoT devices) means that data collection and processing methods must constantly adapt.
* Inefficient ETL (Extract, Transform, Load) Processes:
  * ML related ETL processes often require extensive manual effort, are prone to human error, and are time-consuming, leading to delays and inefficiencies.
  * The frequent lack of use of automated tools for data extraction, transformation, and loading can lead to inconsistencies and errors.
* Data Quality Issues:
  * Data can become contaminated due to errors in collection, processing, or merging from different sources, leading to misleading or incorrect conclusions.
  * The journey of data from its source to its use in AI models is often not transparent, making it difficult to trace back and understand the origins and transformations of the data.
  * Many data management systems are not flexible enough to adapt to changing data requirements or integrate new data sources quickly. 
  * Over time, data can evolve (data drift), leading to shifts in patterns that are not accounted for in the original model training, causing models to become outdated or inaccurate

Currently, there's not one solution that solves single-handedly all those challenges in dataset creation for ML. 
On other hand there are solution that tackle those in traditional ETL like Segment, Airbyte, Stitch , Fivetran.
I expect those tools to start providing dataset creation feature for ML datasets. But they have not as well. 
But we if we can move first we can corner small segment.

# Proposed Solution Components:

* Source Plugins (POC done):
  * Extend VDK to include Source plugins, enabling users to specify dataset generation in Python. 
  * Leverage VDK's ingestion capabilities to send data to various destinations but ehance htem to support less structured and binary data.
  * Provide no-code user workflow allowing quickly to create new datasets 
* Metrics Abstraction (not done):
  * Define standard metrics for each data source, automating their computation.
* Automated Update Mechanism (already exists):
  * Fetch updates from data sources automatically, computing standard metrics. 
  * Utilize VDK's deployment and scheduling capabilities for job management. 
* Report Generation (not done):
  * Generate comprehensive reports for each data import, highlighting anomalies and operational metadata. 
  * Streamline the investigation process for potential data issues. 
* Integration with Centralized Repository (POC done):
  * Store data and reports in a central hub (e.g., HuggingFace Datasets) for easy access and examination.

# Benefits 

## Handling complexity of data sources
* Standardized Data Extraction (provide by Data Source Plugins)
  * VDK's plugin architecture enables standardized extraction from diverse data sources. 
    This approach simplifies the integration of all kinds of data, mitigating the challenge of data format diversity.
    This enables to use standard(open source) way for extracting data while the data itself is kept entirely private. 
* Adaptability to Evolving Sources
  * The ability to rapidly develop and integrate new plugins allows VDK to adapt to evolving data sources, 
    This ensures that the datasets remain relevant and up-to-date.

## Streamlining Inefficient ETL Processes:

* Automated ETL Workflow:
  * VDK reduces the manual effort in ETL processes by automating data extraction, and loading. 
    This automation reduces human error and speeds up the ETL process, leading to more efficient dataset creation.
* Incremental Extraction:
  * Through plugins, VDK supports incremental data extraction, which is crucial for managing large volumes of data efficiently.
   This feature helps in minimizing data redundancy and optimizing resource usage.
* ETL in a Notebook:
  * The ability to directly write the (near codeless) ingestion flow in a notebook cell would speed up initial dataset creation 
  The user then can get a data frame with the data and further manipulate it (clean it, filter it for their specific use case)

## Improving Data Quality
* Quick error triaging
  * VDK's mechanisms and hooks for automatic error recovery and error categorization streamlines first error triaging routing to correct channel if it cannot self-heal.
* Error Detection and Handling:
  * By identifying and addressing errors early in the data pipeline, VDK ensures the creation of high-quality datasets.
* Metadata and Metrics Integration: 
  * Providing metadata and metrics with data extraction gives a clear understanding of the data quality.
    This aids in troubleshooting and auditing.
  * A capability to generate detailed reports for each data import enhances the traceability of the data journey


# Risks 

* A lot of ML projects are still very immature so likelihood organization still struggle with finding GPU servers and setting them up, learning how to do the training itself (what algorithms, setup), so while dataset prep and creation is important it may not be a priority for them yet. 
* The POC gather metadata but where would metrics and metadata be stored and how report would be generated is not decided yet
* The debugging workflow needs to be improved (made easier and faster than it is currently). It's important to be able to capture data frame of the source and allow users to either build new data source on top of the original easily with their own business logic for filtering/cleaning. 

# Summary 

* For Plugin Developers The Data Sources Plugin API should allow developers to create versatile data source plugins with built-in features for secure connections and data filtering.
  The API should be designed for easy extensibility, focusing on reusability.

* For Data Users VDK Data Sources User API should simplify data ingestion with minimal configuration and optional data transformation features.
  Metadata and metrics are integrated, providing transparency and control over data quality.

* For Operators VDK supports should support or enable features like data partitioning, rate limiting, and backpressure for scalable operations. Monitoring, logging, and alerting are comprehensive, while auto-recovery and rollback add resilience.
