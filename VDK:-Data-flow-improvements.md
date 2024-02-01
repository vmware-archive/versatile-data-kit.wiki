## Current state

## Problem statement

## Proposed solutions

### Execute whole SQL scripts

### Use available database plugins for fetching data

### Pass data between steps


10_run_sql.py
```sql

SELECT name, job_title, city, email from users;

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