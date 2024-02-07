A typical Processing job:

- Creates a materialized view
- Data comes from a source database
- Data goes to a target database
- Data in the target database is in a star schema
- Schema is populated using standard fact/dimension loading strategies (relevant ones are implemented in the platform, so it is 1-liner in terms of Data Job code)


## VDK provides: 
* SQL and Python parameterized transformations.
* Extensible templates for data modeling.
* Creates a dataset or table as a product.

## Get started with transforming data:

➡ [Data Modeling: Treating Data as a Product](https://github.com/vmware/versatile-data-kit/wiki/Data-Modeling-Guide:-Treating-Data-as-a-Product)<br>
➡ [Processing data using SQL and local database](https://github.com/vmware/versatile-data-kit/wiki/Processing-data-using-SQL-and-local-database)<br>
➡ [Processing data using Kimball warehousing templates](https://github.com/vmware/versatile-data-kit/wiki/SQL-Data-Processing-templates-examples)

## VDK Templates
VDK provides [SQL Data Processing Templates](https://github.com/vmware/versatile-data-kit/wiki/SQL-Data-Processing-templates-examples):<br>
➡ [Slowly Changing Dimension Type 1](https://github.com/vmware/versatile-data-kit/wiki/SQL-Data-Processing-templates-examples#overwrite-strategy-slowly-changing-dimension-type-1)<br>
➡ [Slowly Changing Dimension Type 2](https://github.com/vmware/versatile-data-kit/wiki/SQL-Data-Processing-templates-examples#versioned-strategy--slowly-changing-dimension-type-2)<br>
➡ [Append Strategy](https://github.com/vmware/versatile-data-kit/wiki/SQL-Data-Processing-templates-examples#append-strategy-fact)<br>
➡ [Insert Strategy](https://github.com/vmware/versatile-data-kit/wiki/SQL-Data-Processing-templates-examples#insert-strategy-fact)


### ➡️ Next Section: [[Data Processing Templates|SQL-Data-Processing-templates-examples]]
