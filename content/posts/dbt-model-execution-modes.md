+++
title = 'DBT Model Execution Modes'
date = 2026-11-28T10:00:00+07:00
draft = false
tags = ['dbt']
+++


# DBT Model Execution Modes

A simple SELECT WHERE statement only exists in demos. Actual production will run very different queries depending on your config and flags:

```sql
-- config: materialized='incremental'
INSERT INTO schema.target
SELECT ...
FROM source
WHERE dt > '2026-11-30';

-- config: materialized='incremental', unique_key='id', incremental_strategy='merge'
MERGE INTO schema.target AS target
USING (
    SELECT ...
    FROM source
    WHERE dt > '2026-11-30'
) AS source
ON target.id = source.id
WHEN MATCHED THEN UPDATE SET ...
WHEN NOT MATCHED THEN INSERT ...;

-- config: materialized='incremental', incremental_strategy='insert_overwrite'
INSERT OVERWRITE TABLE schema.target
PARTITION (dt)
SELECT ...
FROM source
WHERE dt > '2026-11-30';

-- --full-refresh
CREATE OR REPLACE TABLE schema.target
AS
SELECT ...
FROM source;
```
