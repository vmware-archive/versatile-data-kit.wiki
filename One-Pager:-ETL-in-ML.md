
# Background

Likely cycle under which a GenAI or ML model can be developed would be (based on https://www.datascience-pm.com/managing-generative-ai-projects/ and https://www.datascience-pm.com/crisp-dm-2/
 
<img src="https://www.datascience-pm.com/wp-content/uploads/2021/02/CRISP-DM.png" width="400" />

Slightly adapted (merges the first two steps in CRISP-DM and adds Monitoringing/Maintenance phase

1.	**Planning (Business Understanding and Data Understanding)**:
      - Defining Objectives: Establishing clear goals for the model. Understanding the needs and preferences of the intended users.
      - Data Discovery: What data is available and useful
      - **Tools**: Jira, Data Catalogs 
2.	**Data Collection and Preparation:**
      - Data Sourcing: Gathering relevant data, which can include text conversations, books, articles, or any other text relevant to the intended function of the model.
      - Data Cleaning and Preprocessing: Removing irrelevant or sensitive information, correcting errors, and formatting the data for model training.
      - **Tools**: BeautifulSoup, requests (for web scraping/downloading data), Python (Pandas, NumPy) (for data exploration and analysis), ETL tools. OpenRefine (for cleaning)
3.	**Model Design and Development:**
      - Algorithm: Choosing the appropriate machine learning algorithms and architectures (transformers, using or not pre-trained model and so on)
      - Prototyping: Building a preliminary version of the model to test and refine the core functionalities.
      - Training the Model: Feeding the prepared data into the model to learn patterns and responses. This phase often involves adjusting parameters and optimizing performance.
      - **Tools**: TensorFlow, PyTorch (for building and training models), Huggingface (for reusing and storing models)
4.	**Testing and Evaluation:**
      - Functional Testing: Ensuring the chatbot operates as intended in various scenarios.
      - Performance Evaluation: Assessing accuracy, response time, and relevance of the chatbot's responses.
      - User Testing: Collecting feedback from potential users to understand how well the chatbot meets their needs and expectations.
      - **Tools:** TensorFlow, PyTorch (for evaluating model performance), Python/pytests (for testing)
5.	**Deployment:**
      - Deployment: Launching the model in its intended environment, such as a website, mobile app, or social media platform.
      - **Tools:** Cloud.  Docker/Kubernetes (for containerization and orchestration)
6.	**Monitoring and Maintenance:**
      - Performance Monitoring: Regularly checking the models’ performance to ensure it continues to meet the desired standards.
      - Updates and Maintenance: Updating the model  with new information, fixing bugs, and making improvements based on ongoing user feedback.
      - **Tools**: Existing application monitoring tools (Wafefornt, prometheus, DataDog, etc.),   great_expectation/apache griffin (quality metrics collection)

# Overview

When it comes to data collection and preparation there not a lot of tools that can help make this efficiently. 
Extracting and loading data is still semi manuial process where users use libraries like BeautifulSoup or requests or other and have to write the extraction logic themselves. 
Those datasets are curated and transformed using adhoc manual scripts that are hard to reproduce later, may not even be versioned controlled with few testing practices. 
This naturally leads to poor quality data used in a data modeling later. 
The datasets and job are rarely deployed sitting in a notebook server (be it cloud or local). 
 
# Needed capabilities from ETL tool like VDK can provide

## Data Collection and Preparation phase

* Data Collection: ML and Gen AI models require clean, structured, and well-prepared data.  VDK can help in extracting data from various sources,  and loading it into a data repository
  * Data Ingestion functionality provide fast, robust way to ingest data with no code
  * Define sources and destinations as plugins - decoupling extraction and loading and execution increasing dev scalability (could be developed independently) and quality (SME develop each part).
  * (not yet developed) Metrics collection on that data for quick reporting and quality
* Data Cleaning and Transformation:  Functionalities for data cleaning, transformation is essential for preparing data in a way that ML and Gen AI algorithms can effectively learn patterns
  * Templates would allow for higher level abstractions for transformation to be developed . 
    * But what? That requires some collaboration wth users to build meaningful templates
* Collaborative Development:
    * The plug-in based architecture of VDK allows different team members to work on distinct aspects of the data pipeline independently
    * VDK's support for templates can facilitate the sharing of best practices and common patterns across the team.

* Support for Complex Transformations
  * VDK  Python support means that it can integrate with libraries like Ray or PySpark for more complex data transformations with little effort.
 
## Deployment phase 

* Automation: This reduces manual intervention, ensures consistency in data preparation, and saves time, making it easier to iterate and experiment with ML models.
  * Single click deploy
  * Notebook productionization and automation would mean ML protyping and exploraty data analysis can move to production very fast.
  * The Kubernetes-based architecture ensures that VDK can scale efficiently, handling growing data demands typical in AI and ML projects

## Monitoring and Maintenance phase
* The ability to automate and monitor data jobs would enhance operational effiency
* Versioning and Auditing:  Providing a historical record of data transformations and the version of code that produced it. This is important for reproducibility, compliance, and debugging in ML projects.
  * Jobs versioning
  * Lineage


# Gaps and risks in VDK 

* Most of the data is binary type of data (text files, audio/video files) expect associated metadata which is record structure (think json). While VDK focus is on relational/record-structure data ingestion and transformation.
* Transformations on that type of data are more frequently done with pandas or pyspark or similar tool. VDK focus is on SQL
* Lineage and Data Sources are still POC
* For Deployment/Monitoring parts VDK Control Service is not effortless to install on Cloud (it's not single click which cloud users are accustomed to). 