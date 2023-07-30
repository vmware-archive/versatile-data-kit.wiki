
# Introduction 

Versatile Data Kit provides data engineers with an end-to-end solution. It provides ingestion capabilities, processing, and warehousing functionalities. The goal of this guide is to give users tips on how to turn the data they ingest into meaningful, cleansed, and functional data tables, from which key insights can be derived.  This guide assumes that you have basic knowledge about SQL, data pipelines, and Versatile Data Kit.  

# What is a Data Lake?

To be able to process data, one first needs to ingest data. The Data Lake is the place where data initially lands. Data in the lake is structured, and is accessible through SQL, but 'raw'. It's stored in a model very close to the source system and at the finest level of granularity. No cleansing, business logic or aggregations have been applied. As such, quite often, one must first curate this raw data into cleaned and business-oriented data. This is where the data warehouse and data marts come in.

# What is a Data Warehouse and Data Marts, and why use them?

A Data Warehouse is a repository for curated datasets, which are ready to be easily used by the business for specific use-cases. Data Marts are subsets of the data warehouse and are owned by different teams and oriented towards different lines of business. The key difference between a data lake and a data mart is that data lakes store vast amounts of raw data (i.e. telemetry data for products or services) without a predefined structure. In contrast, the data mart contains a smaller amount of data (built from the raw source data stored in the lake) with a specific use-case in mind by applying transformations and aggregations to the raw data. Thus, data marts provide a single source that could later be used for reporting, analytics, data science, and powering data driven applications.

# How to Model Data Marts?

The short answer is that it all depends on the team's use case. Below, we outline some common ways.

## Simple (filtered or aggregated) tables 

You can save smaller (filtered or aggregated) versions of your data lake tables in a data mart. This way your reports will be based on smaller tables, thus improving efficiency and speed. This is a straightforward choice if your tables are unrelated to each other and are frequently used for reporting.  

```sql
CREATE TABLE IF NOT EXISTS mart_model_example.fact_sales(
    order_id                  INT       COMMENT 'Primary key; Foreign key to mart_model_example.dim_time',
    product_id                INT       COMMENT 'Foreign key to mart_model_example.dim_product',
    customer_id               STRING    COMMENT 'Foreign key to mart_model_example.dim_customer',
    employee_id               INT       COMMENT 'Foreign key to mart_model_example.dim_employee',
    total_sales               BIGINT    COMMENT 'Total sales per order',
    total_quantity            BIGINT    COMMENT 'Total quantity per order',
    pa__arrival_ts            TIMESTAMP COMMENT 'The time at which a record arrived in the data lake'
)
COMMENT 'UK: order_id, provides sales information per order id'
```

## Simple Views

If you are frequently writing the same script, it may be useful to save it as a [view](https://www.w3schools.com/sql/sql_view.asp). A view is essentially a virtual table from the result of pre-defined (and stored) SQL script. This SQL script can join multiple tables, filter, aggregate, or perform some other logic on one or more tables. The results from a view are updated each time you open/call the view and the results themselves are not physically stored in the database. Views are typically used when working with smaller tables (less than 1 million records/rows). Otherwise, you might consider materializing the view by storing the result as a table.  

```sql
CREATE VIEW IF NOT EXISTS mart_model_example.vw_fact_sales
AS
    SELECT CAST(order_id AS INT) AS order_id,
        TRIM(LOWER(customer_id)) AS customer_id,
        SUM(CAST(total_sale AS INT)) AS total_sales,
        SUM(CAST(quantity AS INT)) AS total_quantity,
    FROM history_staging.store_sales_example
    GROUP BY
        CAST(order_id AS INT),
        TRIM(LOWER(customer_id))
```

## Normalisation

[DataCamp](https://campus.datacamp.com/courses/database-design/) defines it as a database design technique, which divides tables into smaller tables and connects them via relationships. The goal is to reduce redundancy and increase data integrity. There are different levels of normalisation based on the desired storage optimisation and data integrity. However, with intense normalisation come query complexity and computational burdens. Queries will become much more complex to write (multiple joins) and will require larger compute. For a more thorough dive into normalisation, please refer to [here](https://en.wikipedia.org/wiki/Database_normalization#Satisfying_2NF) and [here](https://www.simplilearn.com/tutorials/sql-tutorial/what-is-normalization-in-sql#:~:text=Normalization%20is%20the%20process%20to,data%20from%20the%20relational%20tables.).

## Star Schema

Oftentimes the raw data or the business use-case require the use of multiple tables, which are related in nature. In addition, we would like our data to be of use to other teams and should be modeled in a straightforward and logical manner. To accomplish this, we can utilize the dimensional model and the star schema.  

#### Fact table
A fact table contains measures of a certain metric. For example, a store's sales would be a fact table, where each record/row would be a sale made by that store. This type of table changes regularly and is designed to connect to one or more dimension tables. 

#### Dimension table
Dimension tables connect to the fact table to provide more descriptive information about a record. This descriptive information does not change very often or at all. For example, a dimension table can add descriptive information about a product. 

The Star schema's dimension tables are extended to one dimension. This means that a dimension table is only related to a fact table and is not further normalised into other dimension tables. [Below is a simple example](https://www.fivetran.com/blog/what-is-a-database-schema) of such a Star schema.
 
<img alt="star schema" src="https://github.com/vmware/versatile-data-kit/assets/2536458/824fac0f-c34e-4149-9914-5c328cc8d522" width=50% height=auto />


Using store sales example, a [possible Star schema could look something like the following](https://www.geeksforgeeks.org/star-schema-in-data-warehouse-modeling/?ref=lbp). In this example, you have a fact table that contains the store's sales, and IDs for each attribute (product, order, customer, and employee) that are used to link to the dimension tables to acquire more information, if needed. Everything is one left join away.

 
<img alt="star schema example" src="https://github.com/vmware/versatile-data-kit/assets/2536458/ffafb275-d5b6-461e-9b5a-d16ce68d41e5" width=50% height=auto />

## Snowflake schema 

The easiest way to think about the Snowflake schema is an extension of the Star schema. This is because the dimension tables are further normalized to save storage by reducing redundancy (and to optimize data integrity). 

However, the Snowflake model can also greatly increase the complexity of modeling and querying. In addition, when working with an object storage DB, compute is more expensive than storage. Thus, the Snowflake schema is more computationally burdensome than the Star schema. As such, it is often avoided. [Below is a simple example](https://www.fivetran.com/blog/what-is-a-database-schema) of a Snowflake schema. 
 
<img alt="Snowflake schema example" src="https://github.com/vmware/versatile-data-kit/assets/2536458/0069db23-dae7-4adf-9ac4-ad96c97fc6f6" width=50% height=auto />

# Video Webinar on Practical Dimensional Modeling 101

Checkout [the video from one of our community meetings here](https://youtu.be/IwvY4BfNeFk?t=1421)

# Data Mart Loading Strategies 

With the theory taken care of, it's important to talk about the logistics of building the tables in a data mart. The [Versatile Data Kit (VDK)](https://github.com/vmware/versatile-data-kit) provides users with templates that easily load data into a data mart, based on a table's characteristics.  

Typically, users enact the append or overwrite strategies on fact tables and the overwrite or versioned strategies on dimension tables, but that need not be the case for everyone. It depends on the intricacies of your data and use-case.

To get the full list of available Versatile Data Kit templates visit [SQL Data Processing Templates Examples](https://github.com/vmware/versatile-data-kit/wiki/SQL-Data-Processing-templates-examples)

# Wrap-up

[ Edit: Congratulations on completing this tutorial! (Edit this part as you feel, with your free-form congrats sentence) ]

### Conclusion
[ Edit: Summarize important lessons you'd like users to take away from the tutorial. ]

### What's Next?
[ Edit: Help users along their journey by providing the next steps - these might be recommended reading, supplementary resources, or even another tutorial. ]


## Checklist before publishing
- [ ] I have read the [Versatile Data Kit Tutorial guidelines](https://github.com/vmware/versatile-data-kit/wiki/Tutorial-Guidelines).
- [ ] Is the goal clear and can be found within the first 30 seconds of opening your tutorial?
- [ ] Are the steps clear and actionable for accomplishing the task your reader needed help with?
- [ ] Is it possible to complete your tutorial within 15-30 minutes?
- [ ] Do you have at least 1-2 images/visuals/media in your tutorial?
- [ ] Did you spell-check and proofread? [Grammarly](https://app.grammarly.com/)
- [ ] Is it easy to read? [Hemingway](https://hemingwayapp.com/). [Quillbot](https://quillbot.com/) is good for fluency and paraphrasing.
- [ ] Did you check and fix the accessibility issues? [WAVE](https://wave.webaim.org/)
- [ ] Is there a Call to Action / Next Steps?
- [ ] Test with a user if the tutorial is understandable - if applicable and if possible
