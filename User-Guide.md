> :warning: IN PROGRESS

- [Ingesting data](#ingesting-data)
- [Data Job Properties](#data-job-properties)
- [Data Job Configuration](#data-job-configuration)
- [Python dependencies (requirements.txt)](#python-dependencies--requirementstxt-)
- [Resiliency](#resiliency)
- [Data Jobs Development Workflow](#data-jobs-development-workflow)

<!-- Table of contents generated with markdown-toc: http://ecotrust-canada.github.io/markdown-toc -->



See the [documentation of the job_input object methods](https://github.com/vmware/versatile-data-kit/blob/main/projects/vdk-core/src/vdk/api/job_input.py) for details about the capabilities.

Only scripts which have implemented run(job_input) method will be executed.<br>
VDK will not execute any other Python files and can be used to store common code (libraries) to be reused in job steps.

Note: Query parameter substitution works the same way for SQL scripts and Python: job_input.execute_query() method.

# Ingesting data  
As usual - it is a one-liner, e.g.:

Example: send any JSON-able Python object for ingestion
```python
job_input.send_object_for_ingestion( {'some number': 4098, 'some text': "hi!"}, "name_of_table_that_receives_the_data" ) # Every Python object is a dictionary, so we are showing an example with a dictionary here.
```
For real-life production examples you can check [[examples]], e.g. example-ingest-from-api.

# Data Job Properties
Data jobs support properties stored in Control Service API by default (plugins can extend this). Job properties serve to:

- store credentials securely
- store Data Job state
- store job deployment configuration 

The [IProperties](https://github.com/vmware/versatile-data-kit/wiki/dictionary#data-job-properties) interface in JobInput is used to manipulate the properties.

To be able to use Data Jobs properties, You can then manipulate the properties using a code like this one:

```python
def run(job_input: IJobInput):
    properties = job_input.get_all_properties()
    properties["db_pass"] = "the password goes here"
    job_input.set_all_properties(properties)
```
or using CLI 
```bash
vdk properties --help
```

# Data Job Configuration

In order to see how to configure Data Job run (locally) e.g how to set credentials, ingestion endpoints, etc.

```python
vdk config-help
```

## config.ini

Here, the Data Job owner team, execution schedule and notifications are setup. 
The file follows the python ConfigParser format.

This is an example config file:

```
[owner]
team = my-team

[job]
schedule_cron = 30 22 * * *
python_requirements_file = other-requirements.txt

[contacts]
notified_on_job_failure_user_error = user1@vmware.com, user2@vmware.com, team1@vmware.com
notified_on_job_failure_platform_error = user1@vmware.com
notified_on_job_success =
notified_on_job_deploy = user1@vmware.com
```

#### team
Specified which is the [team](https://github.com/vmware/versatile-data-kit/wiki/Features#teams-support) that owns the Data Job. Value is case-sensitive and must be an actual team name. Generally, it should be auto-populated when creating a job. It is primarily for information purposes. Changing it won't have effect.

#### schedule_cron
cron scheduling format is described here: https://en.wikipedia.org/wiki/Cron.
The cron expression is evaluated in UTC time.
If it is time for a new job run and the previous job run hasn’t finished yet, the old execution is left to finish and the new execution is skipped

#### [contacts]
Semicolon-separated list of email addresses that will be notified with email message on a given condition.
You can also provide email address linked to your Slack account in order to receive Slack messages.
To generate Slack linked email address follow the steps here.

###### notified_on_job_failure_user_error
Semicolon-separated list of email addresses to be notified on job execution failure caused by user code or user configuration problem.
For example: if the job contains an SQL script with syntax error.

###### notified_on_job_failure_platform_error
Semicolon-separated list of email addresses to be notified on job execution failure caused by a platform problem, including job execution delays.

###### notified_on_job_success
Semicolon-separated list of email addresses to be notified on job execution success.

###### notified_on_job_deploy
Semicolon-separated list of email addresses to be notified of job deployment outcome.
Notice: If this file is malformed (file structure is not as per ConfigParser), then an email notification will NOT be sent to the recipients specified here.

###### enable_attempt_notifications
_(If enabled by Control Service operators)<br>_
Flag to enable or disable the email notifications sent to the recipients listed above for each Data Job run attempt. The default value is True.

###### enable_execution_notifications 
_(If enabled by Control Service operators)<br>_
Flag to enable or disable email notifications per Data Job execution and execution delays. The default value is True.

See Dictionary for difference between [[Job Attempt|dictionary#data-job-attempt]] and [[Job Execution|dictionary#data-job-execution]]

###### notification_delay_period_minutes 
_(If enabled by Control Service operators)<br>_

Specifies the time interval (in minutes) that job execution is allowed to be delayed from its scheduled time before a notification email is sent. These emails are sent to the addresses configured in the notified_on_job_failure_platform_error property. The default value is 240 (i.e. 4 hours).

# Python dependencies (requirements.txt)
This file is needed when we have a Data Job that uses external python libraries. It is only applicable to Data Job runs over the Cloud (kubernetes) infrastructure. The effect is the same as executing 'pip install -r requirements.txt'.
For local runs of the job, you will need to install the requirements manually in your execution virtualenv.

requirements.txt file follows a specific format that is described here: https://pip.pypa.io/en/stable/reference/pip_install/#example-requirements-file.

We recommend to explicitly specify the versions of the dependencies and to use fixed versions. This makes the Data Job builds much more stable and reproducible.
Do not override VDK version, all jobs are automatically running the same (maybe latest) version of VDK thus ensure better quality and reproducibility.

# Resiliency

All Data Jobs should be atomic and idempotent - should be OK for a job to fail somewhere in the middle; subsequent restart should not cause data corruption.

Once deployed, (if operators of Control Service have enabled it) Data Jobs will be automatically restarted on errors caused by infrastructure issues (e.g. intermittent issues with network connectivity).


# Data Jobs Development Workflow

![](vdk-data-job-lifecycle-diagram.png)

The deployment/un-deployment/modification of Data Jobs is done using VDK Command Line interface (which is user friendly wrapper against Control Service API).

See `vdk --help` for full details and examples on how those commands work.
