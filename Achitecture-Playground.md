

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

![VDK Control Service Container Diagram](https://github.com/vmware/versatile-data-kit/assets/36246462/1fbc0304-53a8-4a25-ba0c-e9fd271bf0f6)

Diving deeper into the VDK Control Service, the entry point from data practitioner's perspective is
* VDK Frontend UI which is used for operating and monitoring of data jobs. 
* [VDK Rest API](https://iaclqhm5xk.execute-api.us-west-1.amazonaws.com/data-jobs/swagger-ui/index.html#/) (through VDK Control CLI or Notebook UI) which is used to deploy and configure data jobs. 

From operator's perspective: 
* Operators use provided [helm chart](https://github.com/vmware/versatile-data-kit/wiki/Installation#install-versatile-data-kit-control-service) to install, and configure the Control Service deployment and the needed data infrastructure.

#### VDK Frontend UI
VDK Frontend UI is an Angular-based web application. It relies on VDK Rest API and especially for almost all read operations on the [Rest GraphQL Query API](https://iaclqhm5xk.execute-api.us-west-1.amazonaws.com/data-jobs/swagger-ui/index.html#/Data%20Jobs/jobsQuery) .

#### Builder Job
Builder Jobs are used to build and release users' data jobs. Those are system jobs used during deployment to will install all dependencies and package user data job. Builder Jobs interacts with Git to read the source code and with Container Registry (e.g. Docker) in order to store the data job image. Operators can provide custom builder image with further capabilities (for example running system tests to verify data jobs , security features like checking for malicious code, etc.) 

#### Data Job 

The deployment of a data job happens as a CronJob deployment in Kubernetes. CronJob pulls the data job image from the Container Registry upon each execution. The data jobs are run in Kubernetes and monitored in cloud runtime environment via Prometheus, which uses the Kubernetes APIs to read metrics. 

#### Database 

CockroachDB is used to store the data job metadata

#### Rest API

[Control Service Rest API](https://iaclqhm5xk.execute-api.us-west-1.amazonaws.com/data-jobs/swagger-ui/index.html) reflects the usual Data Job Development lifecycle: 
 - Create a new data job when starting on a new use case.
 - Develop, run, and test the data job locally.
 - Deploy the data job in a cloud runtime environment to run on a scheduled basis with monitoring and alerting in case of issues. 

The Rest API is implemented in Java with Spring Boot framework to take advantage of Java's huge ecosystem of libraries. With a few lines of configuration, Spring Boot bootstraps a service with a complete toolchain included but not limited to advanced logging and metrics reporting, declarative persistence and full [REST API with Swagger UI](https://iaclqhm5xk.execute-api.us-west-1.amazonaws.com/data-jobs/swagger-ui/index.html).

## VDK SDK 

![VDK SDK Component Diagram](https://github.com/vmware/versatile-data-kit/assets/36246462/32368d8f-c5c3-4bb2-b01d-a764a138959a)

Diving deeper into the VDK SDK, the entry point from data practitioner's perspective is
 * VDK Data Job framework which provides tools and interfaces to perform ETL operations on data through SQL or Python.

Operators and data practitioners can use VDK Plugin Framework to customize and extend VDK. 

#### vdk-core 

The core component of VDK which contains the Data Job framework and the Plugin Framework

##### Data Job Framework

Data Job framework which gives the users the ability to access different data job development interfaces.

Users create [data jobs](https://github.com/vmware/versatile-data-kit/wiki/dictionary#data-job). Each data job can contain multiple [steps](https://github.com/vmware/versatile-data-kit/wiki/dictionary#data-job-step) executed in alphanumeric order by default (this can be customized). vdk run is used to run a full data job both locally and when deployed in the cloud. Users can install plugins like vdk-notebook that provide IDE for building jobs as well. 
[Job Input](https://github.com/vmware/versatile-data-kit/blob/main/projects/vdk-core/src/vdk/api/job_input.py) provides different capabilities for ingesting data, transforming data with templates, accessing properties and secrets, etc. 

##### Plugin framework 

The plugin framework exposes many different types of hooks that can be attached for database-managed connection (e.g. ingest and query impala data in vdk-impala), vdk commands customization (e.g. vdk-control-cli), any phase of data job execution (e.g. add new steps in vdk-notebook plugin) or Data Job framework improvements (e.g. vdk-lineage).

See more details in [here](https://github.com/vmware/versatile-data-kit/tree/main/projects/vdk-plugins#plugins)


