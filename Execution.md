## Data Job Execution
See [Getting Started](https://github.com/vmware/versatile-data-kit/wiki/Getting-Started) on how to run a Data Job.

When scheduled in **Control Service Cloud**, jobs run in a container. 
They have a couple of Gigabytes of local storage, which is available only during the execution of the job. 
Then, the container is deleted.

Those resources can be configured per job during deployment.