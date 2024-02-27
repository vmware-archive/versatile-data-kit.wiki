## Overview

## Problem Statement

## Implementation

### Configuration

**Option 1: Nest ingestion database configurations**

```ini
[vdk]
; general vdk config

[vdk.ingest]
; general ingestion config

[vdk.ingest.default]
type=oracle
use_secrets=True
user=defaultuser
host=defaulthost.com
port=1522
service_name=default_service
thick_mode=True

[vdk.ingest.oracle1]
type=oracle
use_secrets=True
user=myuser
host=localhost
port=1521
sid=free
thick_mode=True

[vdk.ingest.impala1]
type=impala
use_secrets=True
user=impala_user

[vdk.ingest.duckdb1]
; some other database config

[vdk.ingest.sqlite1]
```

**Option 2: Configure ingestion databases in separate step**

00_configure_ingestion.py

```python
def run(job_input):
    job_input.register_ingestion_db(key="default", type="oracle", host="localhost", port="1521", sid="free")
    job_input.register_ingestion_db(key="oracle_1", type="oracle", host="http://some_host_whatever", port="1522", sid="not_free")
    job_input.register_ingestion_db(key="impala_1", type="impala", host="http://impala_host", database="mydatabase") # <- pass other db-specific properties here
```

### Ingestion API
```python
def run(job_input):
    obj = {"id": 1, "name": "Bob"}
    job_input.send_object_for_ingestion(
        payload=obj, destination_table="name_table"
    )
    job_input.send_object_for_ingestion(
        payload=obj, destination_table="another_table", destination_db="oracle_1"
    )
    job_input.send_object_for_ingestion(
        payload=obj, destination_table="storage_table", destination_db="impala_1"
    )
```
### Ingestion implementation

**Option 1:**

Register the managed connection classes for every database plugin
Support named connections

`router.py`
```python
    def add_connection_class(
        self,
        dbtype: str,
        clazz: Type[ManagedConnectionBase]
    ) -> None:
        """
        Add new connection factory method. See parent doc for more.
        """
        self._supported_connection_types[dbtype.lower()] = clazz

    def get_conn_class(
        self,
        dbtype: str,
    ) -> Type[ManagedConnectionBase]:
        """
        Add new connection factory method. See parent doc for more.
        """
        return self._supported_connection_types.get(dbtype.lower(), None)

    def add_open_named_connection_factory_method(
        self,
        connection_name: str,
        open_connection_func: Callable[
            [], Union[ManagedConnectionBase, PEP249Connection]
        ],
    ) -> None:
        """
        Add new connection factory method. See parent doc for more.
        """
        self._named_connection_builders[connection_name] = open_connection_func
```

Do the same for ingestion.

`ingester_router.py`
```python
    def add_connection_class(
        self,
        dbtype: str,
        clazz: Type[ManagedConnectionBase]
    ) -> None:
        """
        Add new connection factory method. See parent doc for more.
        """
        self._supported_connection_types[dbtype.lower()] = clazz
```

Add an abstract class method that instantiates ManagedConnectionBase from a dictionary

`managed_connection_base.py`
```python
    @classmethod
    @abstractmethod
    def _from_dict(cls, **kwargs):
        """
        override this if you want to support multiple connections and ingestion operations
        """
        pass
```

TODO: Add examples for what's described below

If database plugins want to support multiple databases, they should

1. Extend ManagedConnectionBase
1. Override _connect and _from_dict
1. Call add_connection_class and pass the ManagedConnectionBase child class

We then add a plugin in core that parses all the named configs and instantiates the named connections

```python
    @hookimpl(trylast=True)
    def initialize_job(self, context: JobContext):
        for conn_type, name in self._config.named_connections:
            if conn_type in context.connections.get_supported_conn_types():
                conn_class = context.connections.get_conn_class(conn_type)
                ingest_class = context.connections.get_ingest_class(conn_type)
                context.connections.add_open_named_connection_factory_method(
                    name,
                    lambda: conn_class.from_dict(self._config.get_config_by_name(name))
                )
                context.ingester.add_named_ingester_factory_method(
                    name,
                    lambda: ingest_class(context.connections.get_connection_by_name(name))
                )
```

## Gaps

1. SQL Files
1. Config parsing