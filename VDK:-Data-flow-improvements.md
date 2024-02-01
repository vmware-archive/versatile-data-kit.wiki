## Current state

## Problem statement

## Proposed solutions

### Execute whole SQL scripts

### Use available plugins for fetching data

### Pass data between steps

```sql

SELECT name, job_title, city, email from users;

```

```python

import logging
from vdk.api.job_input import IJobInput

log = logging.getLogger(__name__)


def run(job_input: IJobInput):
    pass
```