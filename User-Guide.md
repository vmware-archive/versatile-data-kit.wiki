> :warning: IN PROGRESS

- [Python dependencies (requirements.txt)](#python-dependencies--requirementstxt-)
- [Resiliency](#resiliency)
- [Data Jobs Development Workflow](#data-jobs-development-workflow)

<!-- Table of contents generated with markdown-toc: http://ecotrust-canada.github.io/markdown-toc -->


See the [documentation of the job_input object methods](https://github.com/vmware/versatile-data-kit/blob/main/projects/vdk-core/src/vdk/api/job_input.py) for details about the capabilities.

Only scripts which have implemented run(job_input) method will be executed.<br>
VDK will not execute any other Python files and can be used to store common code (libraries) to be reused in job steps.

Note: Query parameter substitution works the same way for SQL scripts and Python: job_input.execute_query() method.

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
