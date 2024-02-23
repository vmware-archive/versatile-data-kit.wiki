## Overview

## Problem Statement

## Implementation

### Configuration

**Nest ingestion database configurations**

```ini
[vdk]
; general vdk config

[vdk.ingest]
; general ingestion config

[vdk.ingest.db0]
type=oracle
use_secrets=True
user=myuser
thick_mode=True

[vdk.ingest.db1]
type=impala
use_secrets=True
user=impala_user

[vdk.ingest.db2]
; some other database config

[vdk.ingest.db3]
```

### Ingestion API

### Ingestion implementation