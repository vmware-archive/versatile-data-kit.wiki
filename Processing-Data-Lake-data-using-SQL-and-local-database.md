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

Our data job consists of three SQL steps. The reason the step names are prefixed by numbers is that steps are executed in alphabetical order, so it is a good practice to prefix the steps with numbers, which makes their order clear both to Versatile Data Kit and to other users who might read through the Data Job.

<details>
<summary>10_delete_table.sql</summary>
<pre>
DROP TABLE IF EXISTS employees_simplified;
</pre>
</details>

<details>
<summary>20_create_table.sql</summary>
<pre>
CREATE TABLE employees_simplified (EmployeeId, LastName, FirstName, Email);
</pre>
</details>

<details>
<summary>30_do_processing.sql</summary>
<pre>
INSERT INTO employees_simplified
SELECT EmployeeId, LastName, FirstName, Email FROM employees;
</pre>
</details>

Each SQL step is a separate query:
- The first step deletes the new table if it exists. This query only serves to make the Data Job repeatable;
- The second step creates the table we will be inserting data into;
- The third step inserts the specified columns from the `employees` table into the `employees_simplified` table.

To run the Data Job, we navigate to the parent directory of the Job, and run the following command from a terminal:
```sh
vdk run sqlite-example-job/
```
Upon successful completion of the Data Job, we should see a log similar to this:
<details>
<summary>Result logs</summary>
<pre>
2021-08-25 13:33:24,587=1629887605[VDK] sqlite-example-job [INFO ] taurus.vdk.builtin_plugins.run           cli_run.py:66   run_job         [OpId:1629887604-dfa79f-075626]- Data Job execution summary: {
  "data_job_name": "sqlite-example-job",
  "execution_id": "1629887604-dfa79f",
  "start_time": "2021-08-25T10:33:24.579276",
  "end_time": "2021-08-25T10:33:24.587073",
  "status": "success",
  "steps_list": [
    {
      "name": "10_drop_table.sql",
      "type": "sql",
      "start_time": "2021-08-25T10:33:24.579297",
      "end_time": "2021-08-25T10:33:24.583591",
      "status": "success",
      "details": null,
      "exception": null
    },
    {
      "name": "20_create_table.sql",
      "type": "sql",
      "start_time": "2021-08-25T10:33:24.583630",
      "end_time": "2021-08-25T10:33:24.585494",
      "status": "success",
      "details": null,
      "exception": null
    },
    {
      "name": "30_do_processing.sql",
      "type": "sql",
      "start_time": "2021-08-25T10:33:24.585527",
      "end_time": "2021-08-25T10:33:24.587052",
      "status": "success",
      "details": null,
      "exception": null
    }
  ],
  "exception": null
}
</pre>
</details>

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

## What's next

# TODO: Include a reference to the next example here once we've done the basic ones and decided on an ordering for them.
