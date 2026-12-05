+++
title = 'DBT Event Microbatch'
date = 2026-12-03T10:00:00+07:00
draft = false
tags = ['data', 'dbt']
+++


# DBT Event Microbatch

<table>
<tr>
<td>dbt `is_incremental`</td>
<td>dbt 1.9+ event `microbatch`</td>
</tr>
<tr>
<td>
  
```sql
{{
  config(
    materialized = 'incremental',
    incremental_strategy = 'append'




  )
}}

select
    event_id,
    customer_id,
    event_type,
    event_datetime
from {{ source('source', 'events') }}
{% if is_incremental() %}
  where event_datetime >=
        datetime_sub(current_datetime(),
                     interval 3 day)
{% endif %}

 
```

</td>
<td>

```sql
{{
  config(
    materialized = 'incremental',
    incremental_strategy = 'microbatch',
    event_time = 'event_datetime',
    batch_size = 'day',
    lookback = 3,
    begin = '2025-01-01'
  )
}}

select
    event_id,
    customer_id,
    event_type,
    event_datetime
from {{ source('source', 'events') }}
-- source must not have NULL here
where event_datetime is not null



-- source also needs config:
-- `event_time: event_datetime`
```

</td>
</table>
