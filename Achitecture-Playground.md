

Good open source project arch documents: 
- https://argoproj.github.io/argo-workflows/architecture/
- https://docs.getdbt.com/docs/cloud/about-cloud/architecture
- https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/overview.html
- https://docs.airbyte.com/understanding-airbyte/high-level-view/
- https://docs.metaflow.org/internals/technical-overview
- https://docs.dagster.io/deployment/overview
- https://docs.flyte.org/en/latest/concepts/architecture.html

Great recommendations and documentation practices for architecture: 
- https://c4model.com


# Overview 

Versatile Data Kit allows anyone to implement automated batch data ingestion and data transformation covering the full DevOps Cycle: 
* By ingestion we mean the process of collecting data from various sources and pushing into an analytical data store.
* By transformation we mean the process of building curated datasets, which are ready to be easily consumed by the business for specific use cases 

### Goals

The main goal of the Versatile Data Kit is to enable efficient data engineering. 
 
* VDK aims to provide a simpler, more flexible approach to the development of data that reduces the amount of boilerplate code that data engineers have to write.
* VDK aims to establish and implement good software development and engineering practices, such as, testing, separation of concerns, loose coupling, versioning, code/config separation which make code and datasets more maintainable and testable
* VDK aims to encourage best practices in data engineering, such as providing automated error handling, support for quality, and validation, and making it easy to reuse data modeling techniques.
* VDK aims to enable users to choose to use only the specific functionalities or modules they need and nothing more. And developers can extend the framework with new functionalities as the data ecosystem evolves.

# Architecture

Versatile Data Kit is conceptually composed of two independently usable components: 
- Control Service
- Python-based SDK. 
### 

<p>The Control Service provides all the horizontal components required to configure and run data jobs on any cloud: the UI, and REST APIs for deployment, execution, properties and secrets. Also job scheduling, logging, alerting, monitoring etc. It is tightly coupled with Kubernetes and relies on Kubernetes ecosystem for many of its functionalities.
</p>
<img src="https://github.com/vmware/versatile-data-kit/assets/2536458/7863b3db-6316-48cf-be74-fd756ec92609" width="100%"   />
 
<br><br>

The VDK SDK consists of all user tools that assist in developing data jobs focusing on data ingestion and transformation. 
It can be installed locally on the user's machine to enable a local development experience. 
It follows plugin-oriented architecture where all functionality is built through plugins which enables reconstructing VDK SDK in any flavor depending on the organization's and users' needs.  
<img src="https://github.com/vmware/versatile-data-kit/assets/2536458/a08326e1-80c2-4325-85ec-bae52adb4be9" width="100%" />

## VDK Control Service 

Diving deeper into the VDK Control Service, the entry point from data practitioner's perspective is the VDK Frontend UI. This is Angular-based web application which deals with data job operations. Each UI request is passed to a dedicated REST API which processes it further. 
* For the build and release of data jobs, the REST API relies on the help of a Builder Job which interacts with Git to read the source code and with Container Registry (e.g. Docker) in order to store the data job image. 
* The deployment of a data job happens through a CronJob deployment in Kubernetes that pulls the data job image from the Container Registry. The data jobs are run in Kubernetes and monitored in cloud runtime environment via Prometheus, which uses the Kubernetes APIs to read metrics. Moreover, a CockroachDB is used to store the data job metadata. 
* If one wants to execute data jobs, the REST API turns to the VDK SDK to achieve this. 

Apart from the data practitioners, there are also Operator users that install, configure and operate the needed data infrastructure. 

![VDK Control Service Container Diagram](https://github.com/vmware/versatile-data-kit/assets/36246462/0579aab4-7534-46da-98a6-bea0a8c0f5c5)

## VDK SDK 

From the point of view of a data practitioner, the VDK SDK provides the tools to perform ETL operations on data through SQL or Python data jobs. Using it, one can perform various ingestion and transformation tasks. The vdk-core package contains the Data Job framework which gives the users the ability to access different data job development interfaces such as vdk run which allows data jobs to be executed locally.

On the other hand, an Operator user would benefit from the ability to customize and extend VDK through plugins - work on the configuration and building of plugins. The vdk-core package also contains the Plugin framework which accounts for the VDK extensibility using plugins. Plugin hooks can be attached for DB managed connection (e.g. vdk-impala), vdk commands customization (e.g. vdk-control-cli), any phase of data job execution (e.g. vdk-notebook) or Data Job framework improvements (e.g. vdk-lineage).
![VDK Control Service Container Diagram](https://github.com/vmware/versatile-data-kit/assets/36246462/32368d8f-c5c3-4bb2-b01d-a764a138959a)

