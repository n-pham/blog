+++
title = 'DBT Over-DRY Jinja Anti-Pattern'
date = 2026-11-29T10:00:00+07:00
draft = false
tags = ['dbt']
+++


# DBT Over-DRY Jinja Anti-Pattern


<table>
<tr>
<td>
  
```sql
{% set fields = [
    {'src': 't1', 'col': 'f1', 'alias': 'f1_clean'},
    {'src': 't1', 'col': 'f2', 'alias': 'f2_clean'},
    {'src': 't2', 'col': 'f3', 'alias': 'f3_clean'}
] %}

WITH base AS (
    SELECT
        {% for item in fields %}
            {{ item.src }}.{{ item.col }}
                AS {{ item.alias }}
            {{ "," if not loop.last }}
        {% endfor %}
    FROM {{ ref('t1') }} AS t1
    LEFT JOIN {{ ref('t2') }} AS t2
        ON t1.id = t2.id
    WHERE
        {% for item in fields %}
            {{ item.src }}.{{ item.col }} IS NOT NULL
            {{ " AND " if not loop.last }}
        {% endfor %}
)
SELECT
    {% for item in fields %}
        {{ item.alias }}{{ "," if not loop.last }}
    {% endfor %},
    COUNT(*) AS row_count
FROM base
GROUP BY
    {% for item in fields %}
        {{ item.alias }}{{ "," if not loop.last }}
    {% endfor %}
```

</td>
<td>

```sql






WITH base AS (
    SELECT
        t1.f1 AS f1_clean,
        t1.f2 AS f2_clean,
        t2.f3 AS f3_clean


    FROM {{ ref('t1') }} AS t1
    LEFT JOIN {{ ref('t2') }} AS t2
        ON t1.id = t2.id
    WHERE
      t1.f1 IS NOT NULL
      AND t1.f2 IS NOT NULL
      AND t2.f3 IS NOT NULL

)
SELECT
    f1_clean,
    f2_clean,
    f3_clean,
    COUNT(*) AS row_count
FROM base
GROUP BY
    f1_clean,
    f2_clean,
    f3_clean
```

</td>
</table>