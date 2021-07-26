> :warning: IN PROGRESS (Not working yet)

# **Ingest from REST API example**
# **Prerequisites**
- Read the [**Getting Started Guide**](getting_started.md)
- Have [**VDK installed**](install.md)

# **Data Job Overview**
Third party systems sometimes provide REST API that we can use to extract the business data we need, 
ingest it into Data Lake/Warehouse and create reports in order to draw insights.

For simplicity of this example we will be using this REST API: [**https://jsonplaceholder.typicode.com/users](https://jsonplaceholder.typicode.com/users)
**←** Click to see the response in your browser.


<details>
<summary><i>Example object returned from this REST API</i></summary>
<pre>
```json
{
    "id": 1,
    "name": "Leanne Graham",
    "username": "Bret",
    "email": "Sincere@april.biz",
    "address": {
      "street": "Kulas Light",
      "suite": "Apt. 556",
      "city": "Gwenborough",
      "zipcode": "92998-3874",
      "geo": {
        "lat": "-37.3159",
        "lng": "81.1496"
      }
    },
    "phone": "1-770-736-8031 x56442",
    "website": "hildegard.org",
    "company": {
      "name": "Romaguera-Crona",
      "catchPhrase": "Multi-layered client-server neural-net",
      "bs": "harness real-time e-markets"
    }
  }
```
</pre>
</details>

In this example we will ingest data extracted from the REST API above into table: **sc\_code\_samples\_\_users**

Our data will appear in **sc\_code\_samples\_\_users** with the following structure:


Take notice on how the structure of the JSON above is translated into table columns. For example, see **`company`** key in the JSON object, it's value and how it gets inserted into the table.

### **Create the Data Job Files**
![](ingest-job-files.png)

Name of the data job is defined by the name of the directory. In this case we've named the data job: **example-ingest-from-rest-api**

**10\_get\_from\_api\_and\_send\_for\_ingestion.py** is a python step that will call the REST API and ingest its response into the Data Lake.

**config.ini** and **requirements.txt** are not needed to run Data Job locally. We will skip them in the example.




<details>
<summary><i>10_get_from_api_and_send_for_ingestion.py</i></summary>
<pre>

> **NOTE:**
> *Why is the name of this Python step prefixed with **10**?*
>
> VDK supports having many Python and/or SQL steps in a single Data Job.
> Steps are executed in ascending alphabetical order based on file names.
> Prefixing file names with numbers, makes it easy having meaningful names while maintaining steps execution order.

In this [Python step](todo) we will be using [**job_input.send_object_for_ingestion**](https://todo/taurus/api/job_input.py#L130) to send response from the REST API into the Data Lake.

```python
import requests
 
def run(job_input):
    response = requests.get("https://jsonplaceholder.typicode.com/users")
    response.raise_for_status()
    users_data = response.json()
 
    for user in users_data:
        job_input.send_object_for_ingestion(
            payload=user,
            destination_table='sc_code_samples__users'
        )
```
</pre>
</details> 


### **Code Explanation**
<details>
<summary><i>View detailed code explanation</i></summary>
<pre>

```python
import requests
```
**requests** is a python library that makes easy working with REST APIs.
It is not part of the Python's standard library and needs to be installed before running the Data Job:

*python -m pip install requests*

When scheduling a Data Job, Packages not part of Python's standard library should be added in **requirements.txt**.

```python
def run(job_input):
```

Function named **`run`** is required in order for a python script to be recognized as a Data Job [Python step](https://confluence.eng.vmware.com/display/SuperCollider/Data+Pipelines+User+Guide#DataPipelinesUserGuide-Pythonsteps\(.py\)).

```python
response = requests.get("https://jsonplaceholder.typicode.com/users")
response.raise_for_status()
users_data = response.json()
```

Getting data from a REST API:

1. We make a HTTP GET request to [**https://jsonplaceholder.typicode.com/users**](https://jsonplaceholder.typicode.com/users)
1. Then, we raise\_for\_status() - we want to produce an exception if request to the API was unsuccessful.
1. If the request was successful, we will parse the response JSON text into its representation in a Python dict or list.
   (Response from this specific API results in a list of dictionaries)


```python
for user in users_data:
    job_input.send_object_for_ingestion(
            payload=user,
            destination_table='sc_code_samples__users'
        )
```
Next step is to ingest the collected data into Super Collider Data Lake. We have checked beforehand that ***users\_data*** is a list of dictionaries.
We iterate trough ***users\_data*** and send each dictionary object for ingestion into **sc\_code\_samples\_\_users** table in the Data Lake.

</pre>
</details>

 

### **Run this Data Job**


<details>
<summary><i>Run and test the data jobs locally ...</i></summary>
<pre>

1. Make sure you have created the Data Job directory and that it contains the Python step from above.

2. Run the Data Job from a Terminal.

```bash
vdk run <path to Data Job directory>
```

3. Upon successful execution of a Data Job, you will see these logs in the console:

```bash
2019-10-17 17:07:40,787=1571321261[VDK] example-ingest-from-rest-api [INFO ] vacloud.vdk.command_run              command_run.py:88   run             [OpId:1571321256.7827704]- Execution of example-ingest-from-rest-api completed successfully. Result is:
{
  "steps_list": [
    {
      "type": "python",
      "end_time": "2019-10-17T14:07:37Z",
      "name": "10_get_from_api_and_send_for_ingestion.py",
      "details": null,
      "start_time": "2019-10-17T14:07:37Z",
      "status": "success"
    }
  ],
  "end_time": "2019-10-17T14:07:37Z",
  "dataset_name": "example-ingest-from-rest-api",
  "execution_id": "1571321256.7827704",
  "start_time": "2019-10-17T14:07:37Z"
}
2019-10-17 17:07:40,787=1571321261[VDK] example-ingest-from-rest-api [INFO ] vacloud.vdk.command_run              command_run.py:91   run             [OpId:1571321256.7827704]- Data Job execution finished successfully.
```



After it finsihes data produced from this job run will become available in the Data Lake/Warehouse.

</pre>
</details>





