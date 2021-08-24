## Overview

In this example we will use the Versatile Data Kit to develop a processing Data Job. This job will read data from a local SQLite database, process it and write the result to the same database.

Before you continue, make sure you are familiar with the [[Getting Started|getting started]] section of the wiki.

You can follow along and run this example Data Job on your machine to get first-hand experience working with Data Jobs; alternatively, you can use the code afforded as a template and extend it to make a Data Job that fits your use case more closely.

## Database

We will be using the chinook SQLite database. It is available from [here](https://www.sqlitetutorial.net/sqlite-sample-database/). You can also download it through a Unix-based terminal using the following commands, provided you have the `curl` and `unzip` tools installed:
```sh
curl https://www.sqlitetutorial.net/wp-content/uploads/2018/03/chinook.zip >> chinook.zip
unzip chinook.zip
rm -r chinook.zip
```

You should now find a `chinook.db` file in the same directory that you downloaded the original zip file in.

## Configuration

You can install Versatile Data Kit and the plugins required for this example by running the following command from a terminal:
```sh
pip install quickstart-vdk
```

Your instance of Versatile Data Kit is pre-configured to connect to a SQLite database. We must, however, declare the path of the database we just downloaded as an environment variable.
```sh
export VDK_SQLITE_FILE=*insert path to the SQLite database file*
```

## Data Job

The purpose of our Data Job `sqlite-example-job` is to extract some of the columns from the `employees` table in our database and insert them into a newly-created table called `employees_simplified`.

Our data job consists of one Python step called `10_python_step.py`. The reason the step name is prefixed by 10 is that steps are executed in alphabetical order, so it is a good practice to prefix the steps with numbers, which makes their order clear both to Versatile Data Kit and to other users who might read through the Data Job.
```python
def run(job_input):
    job_input.execute_query("DROP TABLE IF EXISTS employees_simplified")
    job_input.execute_query(
        "CREATE TABLE employees_simplified (EmployeeId, LastName, FirstName, Email);"
    )
    job_input.execute_query(
        """
        INSERT INTO employees_simplified
        SELECT EmployeeId, LastName, FirstName, Email FROM employees;
        """
    )

```
This Python step consists of three queries:
- The first query deletes the new table if it exists. This query only serves to make the Data Job repeatable;
- The second query creates the table we will be inserting data into;
- The third query inserts the specified columns from the `employees` table into the `employees_simplified` table.

To run the Data Job, we navigate to the parent directory of the Job, and run the following command from a terminal:
```sh
vdk run sqlite-example-job/
```
Upon successful completion of the Data Job, we should see a log similar to this:
```
2021-08-23 16:52:26,971=1629726747[VDK] job [INFO ] taurus.vdk.builtin_plugins.run           cli_run.py:66   run_job         [OpId:1629726746-b15eb2-5ce774]- Data Job execution summary: {
  "data_job_name": "job",
  "execution_id": "1629726746-b15eb2",
  "start_time": "2021-08-23T13:52:26.961664",
  "end_time": "2021-08-23T13:52:26.971332",
  "status": "success",
  "steps_list": [
    {
      "name": "10_python_step.py",
      "type": "python",
      "start_time": "2021-08-23T13:52:26.961688",
      "end_time": "2021-08-23T13:52:26.971303",
      "status": "success",
      "details": null,
      "exception": null
    }
  ],
  "exception": null
}
```

After running the Data Job, we can check whether the new table was populated correctly by using the `sqlite-query` command afforded to us by the `vdk-sqlite` plugin, which we can use to execute queries against the configured SQLite database without having to set up a Data Job:
```
vdk sqlite-query -q 'SELECT * FROM employees_simplified'
```

We should see the following output:
```
-  --------  --------  ------------------------
1  Adams     Andrew    andrew@chinookcorp.com
2  Edwards   Nancy     nancy@chinookcorp.com
3  Peacock   Jane      jane@chinookcorp.com
4  Park      Margaret  margaret@chinookcorp.com
5  Johnson   Steve     steve@chinookcorp.com
6  Mitchell  Michael   michael@chinookcorp.com
7  King      Robert    robert@chinookcorp.com
8  Callahan  Laura     laura@chinookcorp.com
-  --------  --------  ------------------------
```
