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

INSERT INTO Products (ProductID, ProductName, CategoryName)
SELECT ProductID, ProductName, CategoryName
FROM Products
INNER JOIN Categories ON Products.CategoryID = Categories.CategoryID;

SELECT * FROM Products;
```

20_run_python.py
```python

import logging
from vdk.api.job_input import IJobInput

log = logging.getLogger(__name__)

@use_data(steps=[10_sql.py])
def run(job_input: IJobInput, data_cache: IDataCache):
    pass
```