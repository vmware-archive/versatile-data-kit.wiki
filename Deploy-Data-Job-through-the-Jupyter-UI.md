# Learn How to Prepare and Deploy a Data Job using VDK in Jupyter Notebook UI

**Time Commitment:** About 5-10 minutes.

## Prerequisites
Before you start with the deployment, please ensure you have the following:

<details>
  <summary><b>Installed Software and Services</b></summary>

- **VDK:** Ensure that the Versatile Data Kit is installed and properly configured.
- **[Control Service](https://github.com/vmware/versatile-data-kit/wiki/Interfaces#control-service:~:text=Parameterized%20SQL-,Control%20Service,-Job%20Lifecycle%20API):** Essential for orchestrating the execution of Data Jobs.
- **Jupyter instance:** Needed to access Jupyter Notebooks.
- **[vdk-jupyterlab-extension](https://github.com/vmware/versatile-data-kit/blob/main/projects/vdk-plugins/vdk-jupyter/vdk-jupyterlab-extension/README.md):** This extension integrates VDK with JupyterLab.
- **[vdk-notebook](https://github.com/vmware/versatile-data-kit/blob/main/projects/vdk-plugins/vdk-notebook/README.md):** Allows the execution of VDK jobs with notebooks.
- **[vdk-ipython](https://github.com/vmware/versatile-data-kit/blob/main/projects/vdk-plugins/vdk-ipython/README.md):** Loads VDK functionalities into IPython environments, allowing enhanced interaction.

</details>

<details>
  <summary><b>Developed Data Job</b></summary>

- Ensure that you have created and developed a VDK Data Job ready for deployment.

</details>

Make sure to have all prerequisites in place to avoid any disruptions during the deployment process.

## Deploying a Job

This page assumes you have already created a job both locally and in the cloud and have developed the job.

### 0. Preparation

- Ensure your Data Job is in a production-ready state. This means tagging all production cells as VDK cells and untagging any you do not want to be ran during the Data Job execution through the side menu shown in the image.

![Example of how to tag cells in Jupyter](https://github.com/vmware/versatile-data-kit/assets/45939426/54246116-be53-439f-bad7-c4c375a43867)

### 1. Deploying the Data Job

- Navigate to the Data Job Directory

- From the menu bar at the top, open the VDK section and select the 'Deploy' option.

![VDK dropdown menu](https://github.com/vmware/versatile-data-kit/assets/45939426/1e09db38-2f15-42c5-886a-fd4104fce8e0)

### 2. Filling Deployment Information

- Enter your job name, team, and describe the latest change to the job in the 'Deployment reason' section.
- The path should be configured automatically if you have navigated to the job directory. 
- Note the tick box which specifies that the job will be ran once before deployment to test the job end-to-end and verify it can pass successfully before deploying it to the cloud.

![VDK Deploy menu](https://github.com/vmware/versatile-data-kit/assets/45939426/411c8859-0096-4c41-84b3-200a8676958b)

### 3. Monitoring Deployment Status

- The previous step will generate this status dialog, informing you that the deploy operation is running.

![Status dialog](https://github.com/vmware/versatile-data-kit/assets/45939426/ae9aee4f-dade-4455-a236-e5cfce4f0cd4)

- Additionally, you can track the time the operation takes by the status button in the upper right corner.

![Status button](https://github.com/vmware/versatile-data-kit/assets/45939426/07557d92-61a5-47e0-9759-c92b867bb497)

### 4. Deployment Successful

- The following dialog will appear when the job deployment request has been successful. Note that the job will require a few minutes to be fully deployed.

![Deployment Success Dialog](https://github.com/vmware/versatile-data-kit/assets/45939426/91b882ff-e4ff-44b3-b3a9-8190e614fe8b)

## Wrap-Up

Congratulations! You have successfully learned how to prepare and deploy a Data Job using VDK in Jupyter Notebook UI. Ensure that you continually revisit the deployment procedure and maintain the Data Job for optimal results and performances.

## What's Next?

You should now be familiarized with how to deploy a developed Data Job to the Control Service through the Jupyter UI.

You can explore the VDK Examples list [here](https://github.com/vmware/versatile-data-kit/wiki/Examples).
