A typical Ingestion job:
- **Extracts data** from various sources** (HTTP APIs, Databases, CSV, etc.).
- Does NOT do any transformations on the data (besides formating the payload to be accepted by target (e.g json serialization)). 
- **Loads** the data to your preferred Ingestion target (database, cloud storage)

# Ingesting data  
As usual - it is a one-liner, e.g.:

Example: send any JSON-able Python object for ingestion
```python

job_input.send_object_for_ingestion(
    {'some number': 4098, 'some text': "hi!"},
    "name_of_table_that_receives_the_data" ) 
    # Every Python object is a dictionary, so we are showing an example with a dictionary here.
```
For real-life production examples, you can check the following examples.


# Ingestion examples:

➡ [Ingesting data from REST API into Database](https://github.com/vmware/versatile-data-kit/wiki/Ingesting-data-from-REST-API-into-Database)<br>
➡ [Ingesting data from DB into Database](https://github.com/vmware/versatile-data-kit/wiki/Ingesting-data-from-DB-into-Database)<br>
➡ [Ingesting local CSV file into Database](https://github.com/vmware/versatile-data-kit/wiki/Ingesting-local-CSV-file-into-Database)<br>
➡ [Incremental ingestion using Job Properties](https://github.com/vmware/versatile-data-kit/blob/main/examples/incremental-ingest-from-db-example/README.md)<br>
➡ [Ingesting data from an authenticated REST API using Secrets](https://github.com/vmware/versatile-data-kit/wiki/Ingesting-data-from-a-authenticated-REST-API-using-Job-Secret)

## Jupyter Ingestion Tutorial 

➡ [VDK Ingestion Tutorial with Jupyter Notebooks
](https://github.com/vmware/versatile-data-kit/blob/main/events/data-sources/README.md)

## Ingestion Videos
▶️ [Data Ingestion Intro](https://youtu.be/JRV_5cxVQDU?si=aeecfMTgiIrl0Xk8)<br>
▶️ [Incremental Ingestion](https://youtu.be/0ZmDz23BLMY?si=PuFvaWn50xTfnSkg)

## All VDK Examples

[All VDK examples can be found here](https://github.com/vmware/versatile-data-kit/wiki/Examples)

### ➡️ Next section: [[Transformation]]