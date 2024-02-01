## Current state

## Problem statement

## Proposed solutions

### Execute whole SQL scripts

### Use available database plugins for fetching data

### Pass data between steps


10_run_sql.py
```sql
CREATE TABLE Products (
    id int NOT NULL AUTO_INCREMENT,
    ProductID int,
    ProductName varchar(255),
    CategoryName varchar(255),
    Count int DEFAULT 0
);

SELECT ProductID, ProductName, CategoryName
FROM Products
INNER JOIN Categories ON Products.CategoryID = Categories.CategoryID;
```

20_run_python.py
```python

import logging
from vdk.api.job_input import IJobInput

log = logging.getLogger(__name__)

@use_data(steps=[10_sql.py])
def run(job_input: IJobInput, data_cache: IDataCache):
    products = data_cache["10_sql.py"]
    for product in products:
        prod_id = product["ProductID"]
        response = requests.get(f'https://api.productcount.com/inv/{prod_id}')
        inv_count = response.json().get("count", 0)
        product["Count"] = inv_count
        job_input.send_object_for_ingestion(payload=product, destination_table="Products", method="oracle")
```