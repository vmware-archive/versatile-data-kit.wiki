Versatile Data Kit (VDK) is a data framework that enables Data Engineers to

 🧑‍💻 develop,<br>
 ▶️ run,<br>
 📊 and manage data workloads, aka [data jobs](https://github.com/vmware/versatile-data-kit/wiki/dictionary#data-job)<br>


# What Problem Does Versatile Data Kit Solve?

* Ingest data from different sources.
* Use Python/SQL and VDK templates to transform data.
* Package, version, and deploy data applications while dealing with credentials, retries, and reconnects.
* Provide built-in monitoring and smart notification capabilities.
* Track code and data modifications for quicker troubleshooting and version rollback.

See our [introduction blog post](https://blogs.vmware.com/opensource/2021/10/07/versatile-data-kit) 

# Quickstart

All getting started work in Google Collab or any installation of VDK. If you have not installed VDK and want to run examples locally, try out quickstart VDK

## Installing quickstart-vdk 


```
pip install quickstart-vdk
```

This installs the core vdk packages and the vdk command line interface. You can use them to run jobs in your local shell environment.
Then you can run 
```
vdk dev-studio --start
```
to start a local notebook server and follow instructions there.

## Getting started with VDK SDK

| [![image](https://github.com/vmware/versatile-data-kit/assets/2536458/69b8d1a9-1933-46c6-a906-5a1f2713b331)](https://github.com/vmware/versatile-data-kit/wiki/Examples#ingestion-examples) | [![image](https://github.com/vmware/versatile-data-kit/assets/2536458/e3230c71-36e3-4307-b0c0-e7cea82d7b8c)](https://github.com/vmware/versatile-data-kit/wiki/Processing-data-using-SQL-and-local-database) | [![image](https://github.com/vmware/versatile-data-kit/assets/2536458/5b45a608-0d7a-4c12-a48d-f588e671bda4)](https://github.com/vmware/versatile-data-kit/wiki/Processing-data-using-SQL-and-local-database) | [![image](https://github.com/vmware/versatile-data-kit/assets/2536458/e2661e7d-374c-4fb1-a975-a9fb17a9e7e1)](https://github.com/vmware/versatile-data-kit/blob/main/examples/incremental-ingest-from-db-example/README.md) | [![image](https://github.com/vmware/versatile-data-kit/assets/2536458/f70386b7-36aa-47c6-ab3e-5f8de79e2277)](https://github.com/vmware/versatile-data-kit/tree/main/projects/vdk-plugins/vdk-lineage) |
|:--------------------------:|:-----------------------------:|:--------------------------:|:---------------------------:|:---------------------------:|
| [Extract data  <br>with<br> VDK Ingester](https://github.com/vmware/versatile-data-kit/wiki/Examples#ingestion-examples) | [Process data with SQL <br>with<br>VDK Managed Connection](https://github.com/vmware/versatile-data-kit/wiki/Processing-data-using-SQL-and-local-database) | [Create a star schema  <br>with<br> VDK Templates](https://github.com/vmware/versatile-data-kit/wiki/Processing-data-using-SQL-and-local-database)  | [Extract data incrementally <br>with<br> VDK Ingester and Properties ](https://github.com/vmware/versatile-data-kit/blob/main/examples/incremental-ingest-from-db-example/README.md)| [Trace your SQL provenience <br>with<br> with installing VDK lineage plugin](https://github.com/vmware/versatile-data-kit/tree/main/projects/vdk-plugins/vdk-lineage) |

## Getting started with VDK Control Service 


| [![image](https://github.com/vmware/versatile-data-kit/assets/2536458/69b8d1a9-1933-46c6-a906-5a1f2713b331)](https://github.com/vmware/versatile-data-kit/wiki/Examples#ingestion-examples) | [![image](https://github.com/vmware/versatile-data-kit/assets/2536458/e3230c71-36e3-4307-b0c0-e7cea82d7b8c)](https://github.com/vmware/versatile-data-kit/wiki/Processing-data-using-SQL-and-local-database) | [![image](https://github.com/vmware/versatile-data-kit/assets/2536458/5b45a608-0d7a-4c12-a48d-f588e671bda4)](https://github.com/vmware/versatile-data-kit/wiki/Processing-data-using-SQL-and-local-database) | [![image](https://github.com/vmware/versatile-data-kit/assets/2536458/e2661e7d-374c-4fb1-a975-a9fb17a9e7e1)](https://github.com/vmware/versatile-data-kit/blob/main/examples/incremental-ingest-from-db-example/README.md) | [![image](https://github.com/vmware/versatile-data-kit/assets/2536458/f70386b7-36aa-47c6-ab3e-5f8de79e2277)](https://github.com/vmware/versatile-data-kit/tree/main/projects/vdk-plugins/vdk-lineage) |
|:--------------------------:|:-----------------------------:|:--------------------------:|:---------------------------:|:---------------------------:|
| [Install VDK Server](https://github.com/vmware/versatile-data-kit/wiki/Examples#ingestion-examples) | [Deploy Job](https://github.com/vmware/versatile-data-kit/wiki/Processing-data-using-SQL-and-local-database) | [Rollback Job to latest stable version](https://github.com/vmware/versatile-data-kit/wiki/Processing-data-using-SQL-and-local-database)  | [Schedule Job](https://github.com/vmware/versatile-data-kit/blob/main/examples/incremental-ingest-from-db-example/README.md)| [Monitor Job with Operations UI](https://github.com/vmware/versatile-data-kit/tree/main/projects/vdk-plugins/vdk-lineage) |





# Installation 
➡️ See the [[Installation]] for more details.
 

## Create and run data jobs locally

```
pip install quickstart-vdk
```

This installs the core vdk packages and the vdk command line interface. You can
use them to run jobs in your local shell environment.

See also the [Getting
Started](https://github.com/vmware/versatile-data-kit/wiki/getting-started)
section of the wiki


# Main Concepts 
➡️ See the [[Interfaces]] for more details.
