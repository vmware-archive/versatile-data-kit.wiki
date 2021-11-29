# Versatile Data Kit Terms Dictionary

### Data Job
Data processing unit that allows data engineers to implement automated pull ingestion (E in ELT) or batch data transformation into Data Warehouse (T in ELT).

### Data Job Step 

A single unit of work for a Data Job. Usually this is SQL or Python file. Steps are executed in an alphanumerical order of their file names. Plugins can provide different types of steps or change execution order.

### Data Job Source 
All Python, SQL files, and requirements.txt (and others) of the Data Job. These are versioned and tracked per job.

### Data Job Properties 
Any saved state, configuration, and secrets of a Data Job. Those are tracked per deployment. They can be used across different job executions. In the future, they should also be versioned.<br>
They can be accessed using [IProperties python interface](https://gitlab.eng.vmware.com/product-analytics/data-pipelines/vdk/-/blob/master/src/vacloud/api/job_input.py#L8) within a data job or CLI vdk properties command.

### Data Job Deployment 
Deployment takes both the build/code and the deployment-specific properties, builds and packages them and once a Data Job is deployed, it is ready for immediate execution in the execution environment. It can be scheduled to run periodically.

### Data Job Run
### Data Job Attempt

Single run of a Data Job. Data Job run is usually referred to when a Data Job is executed locally. A job may have multiple attempts (or runs) in a job execution. 
See [Data Job Execution](#data-job-execution).

### Data Job Execution  
An instance of a running Data Job deployment is called an execution.

Data Job execution can run a Data Job one or more times. If a run (attempt) fails due to a platform error, the job can be automatically re-run (this is configurable by Control Service operators)

This is applicable only for executions in the "Cloud" (Kubernetes). Local executions always comprise of a single attempt.

See [Data Job Attempt](#data-job-attempt).

### Data Job Arguments
A Data Job Execution or Data Job Run can accept any number of arguments when started. Those are unique for each execution/run. They are usually used when Execution is triggered manually by user or when user is developing locally.

### VDK 
VDK is Versatile Data Kit SDK. 

It provides common functionality for data ingestion and processing and CLI for managing lifecycle of a Data Job (see [Control Service](#Control-Service))
 
### Control Service

The "backend" part. It provides [API](http://aff1e6c25782e47f0986f00adf27c1bd-995619779.us-west-1.elb.amazonaws.com:8092/swagger-ui.html) for managing the lifecycle of Data Jobs. 

### VDK Plugins 
Versatile Data Kit provides a way to extend or change the behavior of any SDK command using VDK Plugins. 
One can plugin into any stage of the job runtime. For a list of already developed plugins see [plugins directory here](https://github.com/vmware/versatile-data-kit/tree/main/projects/vdk-plugins). For how to install and develop plugin see [plugin doc](https://github.com/vmware/versatile-data-kit/blob/main/projects/vdk-core/README_PLUGINS.md)

### OpId, ExecutionId, AttemptId

![](https://mermaid.ink/img/eyJjb2RlIjoiXG5ncmFwaCBUQlxuICAgIE9wSWQoT3BJZCAwMSlcbiAgICBBaXJmbG9nREFHKEFpcmZsb3cgREFHKVxuICAgIFZES0FQSShWREsgUkVTVCBBUEkpXG4gICAgRXhlY3V0aW9uMShFeGVjdXRpb25JZDogMDEpXG4gICAgRXhlY3V0aW9uMihFeGVjdXRpb25JZDogMDIpXG4gICAgQXR0ZW1wdDExKEV4ZWMgMDEgQXR0ZW1wdElkOiAwMSlcbiAgICBBdHRlbXB0MTIoRXhlYyAwMSBBdHRlbXB0SWQ6IDAyKVxuICAgIEF0dGVtcHQyMShFeGVjIDAyIEF0dGVtcHRJZDogMDEpXG5cbiAgICBPcElkIC0tPiBBaXJmbG9nREFHXG4gICAgT3BJZCAtLT4gVkRLQVBJXG4gICAgT3BJZCAtLT4gRXhlY3V0aW9uMVxuICAgIE9wSWQgLS0-IEV4ZWN1dGlvbjJcbiAgICBFeGVjdXRpb24xIC0tPiBBdHRlbXB0MTFcbiAgICBFeGVjdXRpb24xIC0tPiBBdHRlbXB0MTJcbiAgICBFeGVjdXRpb24yIC0tPiBBdHRlbXB0MjEiLCJtZXJtYWlkIjp7InRoZW1lIjoiZGVmYXVsdCJ9LCJ1cGRhdGVFZGl0b3IiOmZhbHNlLCJhdXRvU3luYyI6dHJ1ZSwidXBkYXRlRGlhZ3JhbSI6ZmFsc2V9)

OpId identifies the trigger that initiated this job. If left empty it will be auto-generated. OpID is similar to trace ID in open tracing. It enable tracing multiple operations across different services and datasets. For example, it is possible to have N jobs with the same OpID (if Job1 started Job2 then Job1.opId = Job2.opId). In HTTP requests it is passed as header 'X-OPID' by the Control Service. 

For ExecutionId - see definition of [Execution](#data-job-execution)<br>
For AttemptId - see definition of [Attempt](#data-job-attempt)

