- [What is a Data Lake?](#what-is-a-data-lake)
- [What is a Data Warehouse and Data Marts, and why use them?](#what-is-a-data-warehouse-and-data-marts-and-why-use-them)
- [How to Model Data Marts?](#how-to-model-data-marts)
  * [Simple tables](#simple-tables)
  * [Simple Views](#simple-views)
  * [Normalisation](#normalisation)
  * [Star Schema](#star-schema)
      - [Fact table](#fact-table)
      - [Dimension table](#dimension-table)
  * [Snowflake schema](#snowflake-schema)
- [Video Webinar on Practical Dimensional Modeling 101](#video-webinar-on-practical-dimensional-modeling-101)
- [Data Mart Loading Strategies](#data-mart-loading-strategies)
- [Wrap-up](#wrap-up)


<div align="center">
<img alt="Shows the BI/data journey from sources we ingest data into data lake , then from data lake transform into dimension model and use it to provide business insights" src="https://github.com/vmware/versatile-data-kit/assets/2536458/91e7e2be-3e2e-403f-a30a-88cc176a5821" width=80% height=auto />
</div>

Versatile Data Kit provides data engineers with an all-inclusive toolkit for managing data. It covers capabilities from ingestion to processing and warehousing. 

This guide aims to help users convert the raw data they acquire into useful, polished, and functional data products that can deliver key insights. 

A basic understanding of SQL, data pipelines, and Versatile Data Kit is assumed for this guide.



# What is a Data Lake?

Data Lakes serve as the initial landing zone for ingested data.
Data stored here is structured and can be accessed through SQL, yet remains 'raw.' 
It's stored in a model closely mirroring the source system and at the highest level of granularity. 

It lacks any cleansing, business logic or aggregations. 
To transform this raw data into cleaned and business-oriented data products, we utilize the data warehouse and data marts.

# Data Warehouse, Data Marts, and why use them?

### What is a Data Warehouse?

A Data Warehouse serves as a repository for refined datasets. These datasets are processed and ready to be easily utilized by businesses for specific use-cases.

### What are Data Marts?

Data Marts are essentially subsets of the data warehouse. Each data mart is owned by different teams and oriented towards different business lines, allowing each team to focus on their specific data needs.

### Data Lake vs. Data Mart

The fundamental difference between a data lake and a data mart lies in their structure and purpose.

* **Data Lake:** This is where vast amounts of raw data are stored. The data in a data lake, such as telemetry data for products or services, is unrefined and does not have a predefined structure.
* **Data Mart:** In contrast, a data mart contains a smaller amount of data, which is built from the raw source data stored in the lake. Here, transformations and aggregations are applied to the raw data with a specific use-case in mind.
Consequently, data marts provide a single, easily accessible source that can be used later for various purposes including reporting, analytics, data science, and driving data-powered applications.

In the context of a data mart, datasets are treated as products. Like any product, these datasets should be tested, documented, made available, monitored, and operated upon. This is an essential, yet resource-intensive activity. Hence, making strategic decisions regarding the data mart model is of paramount importance.

# How to Model Data Marts?

The short answer is that it all depends on the team's use case. Below, we outline some common ways.

## Simple tables 

You can save smaller (filtered or aggregated) versions of your data lake tables in a data mart. This way your reports will be based on smaller tables, thus improving efficiency and speed. This is a straightforward choice if your tables are unrelated to each other and are frequently used for reporting.  In this case we also parameterize `mart_model_schema_name` to allow us to switch between dev and production easily

```sql
CREATE TABLE IF NOT EXISTS {mart_model_schema_name}.fact_sales(
    order_id                  INT       COMMENT 'Primary key; Foreign key to mart_model_example.dim_time',
    product_id                INT       COMMENT 'Foreign key to mart_model_example.dim_product',
    customer_id               STRING    COMMENT 'Foreign key to mart_model_example.dim_customer',
    employee_id               INT       COMMENT 'Foreign key to mart_model_example.dim_employee',
    total_sales               BIGINT    COMMENT 'Total sales per order',
    total_quantity            BIGINT    COMMENT 'Total quantity per order',
    time_of_sale              TIMESTAMP COMMENT 'The time at which the sale was executed'
)
COMMENT 'UK: order_id, provides sales information per order id'
``` 

## Simple Views

If you are frequently writing the same script, it may be useful to save it as a [view](https://www.w3schools.com/sql/sql_view.asp). A view is essentially a virtual table from the result of pre-defined (and stored) SQL script. This SQL script can join multiple tables, filter, aggregate, or perform some other logic on one or more tables. The results from a view are updated each time you open/call the view and the results themselves are not physically stored in the database. Views are typically used when working with smaller tables (less than 1 million records/rows). Otherwise, you might consider materializing the view by storing the result as a table.  

```sql
CREATE VIEW IF NOT EXISTS {mart_model_schema_name}.vw_fact_sales
AS
    SELECT CAST(order_id AS INT) AS order_id,
        TRIM(LOWER(customer_id)) AS customer_id,
        SUM(CAST(total_sale AS INT)) AS total_sales,
        SUM(CAST(quantity AS INT)) AS total_quantity,
    FROM {raw_data_schema_name}.store_sales_example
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
 
<img alt="screenshot of a diagram depicting a fact table linked with 4 dimension tables" src="https://github.com/vmware/versatile-data-kit/assets/2536458/824fac0f-c34e-4149-9914-5c328cc8d522" width=50% height=auto />


Using store sales example, a [possible Star schema could look something like the following](https://www.geeksforgeeks.org/star-schema-in-data-warehouse-modeling/?ref=lbp). In this example, you have a fact table that contains the store's sales, and IDs for each attribute (product, order, customer, and employee) that are used to link to the dimension tables to acquire more information, if needed. Everything is one left join away.

 
<img alt="star schema example with fact_sales, dim tlme dim_product dim_customer dim_employee" src="https://github.com/vmware/versatile-data-kit/assets/2536458/ffafb275-d5b6-461e-9b5a-d16ce68d41e5" width=50% height=auto />

## Snowflake schema 

The easiest way to think about the Snowflake schema is an extension of the Star schema. This is because the dimension tables are further normalized to save storage by reducing redundancy (and to optimize data integrity). 

However, the Snowflake model can also greatly increase the complexity of modeling and querying. In addition, when working with an object storage DB, compute is more expensive than storage. Thus, the Snowflake schema is more computationally burdensome than the Star schema. As such, it is often avoided. [Below is a simple example](https://www.fivetran.com/blog/what-is-a-database-schema) of a Snowflake schema. 
 
<img alt="Snowflake schema screenshot wiht fact table, dimensions, and subdimensions" src="https://github.com/vmware/versatile-data-kit/assets/2536458/0069db23-dae7-4adf-9ac4-ad96c97fc6f6" width=50% height=auto />

# Video Webinar on Practical Dimensional Modeling 101

Checkout [the video from one of our community meetings here](https://youtu.be/IwvY4BfNeFk?t=1421)

# Data Mart Loading Strategies 

With the theory taken care of, it's important to talk about the logistics of building the tables in a data mart. The [Versatile Data Kit (VDK)](https://github.com/vmware/versatile-data-kit) provides users with templates that easily load data into a data mart, based on a table's characteristics.  

Typically, users enact the append or overwrite strategies on fact tables and the overwrite or versioned strategies on dimension tables, but that need not be the case for everyone. It depends on the intricacies of your data and use-case.

To get the full list of available Versatile Data Kit templates visit [SQL Data Processing Templates Examples](https://github.com/vmware/versatile-data-kit/wiki/SQL-Data-Processing-templates-examples)

# Wrap-up

Congratulations on making it to the end of this tutorial! We've traversed a wide range of topics from understanding the difference between Data Lakes, Data Warehouses, and Data Marts, to learning about various data modeling techniques such as Star and Snowflake schemas. 

### Conclusion

It is important to ensure that data is ingested into a Data Lake with little to no modifications. Data Marts are used to create a well model dataset that can be treated as a product. Furthermore, the decision to use a specific data modeling technique or a particular data mart loading strategy depends heavily on the specific requirements of your use case. The key is to find a balance between computational efficiency, ease of use, and maintenance that best suits your unique situation.

### What's Next?

If you want to go a step further, you can use the Versatile Data Kit to ingest this data into a data lake and then transform and load it into a data mart using the different loading strategies discussed. You can refer to the [Ingestion Examples](https://github.com/vmware/versatile-data-kit/wiki/Examples#ingestion-examples) and [SQL Data Processing Templates Examples](https://github.com/vmware/versatile-data-kit/wiki/SQL-Data-Processing-templates-examples) for assistance.
 
