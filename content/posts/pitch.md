+++
title = 'Pitch'
date = 2025-11-01T10:00:00+07:00
draft = false
tags = []
+++

* Bad is Communication between Product Owner and Data Engineer.

  Better is Communication between Product Owner and Analytics Engineer.

  Best is Communication between Technical Product Owner and Analytics Engineer.
* Drinking is allowed, but needs minimum age to enforce ownership and accountability of the actions. 

  Vibe coding is allowed, but needs minimum years of experience to enforce ownership and awareness of the possible consequences. 
* I know team productivity looking only at their calendar!
* Self healing pipelines using local decision model, with resource monitoring.
* Near realtime test.
* Stakeholders do not use data systems, they use data contracts (shape, grain, semantics, freshness).
* Data-first ≠ infrastructure-first
* Issues solved by Semantics/Ontology can be fixed cheaply upstream.
* STRUCT > VARIANT > JSON > STRING
* 
```
counted_and_ranked as (
    select
        *,
        count(*) over (partition by order_id) as _fanout_count,
        row_number() over (
            partition by order_id 
            order by updated_at desc
        ) as _row_num
    from complex_delta_and_history_logic
)

select
    * except (_row_num)
from counted_and_ranked
where _row_num = 1
- dbt_utils.expression_is_true:
          expression: "_fanout_count = 1"
          config:
            where: "updated_date >= current_date() - 2"
            store_failures: true
```

* Mr. Enterprise: Cost-Cutting Strategy

  Horizontal cutting is better than vertical cutting.
* When you have a hammer, everything looks like a nail.

  When you have a Swiss Army knife, everything looks broken.

  When you have AWS, Azure, Databricks, or GCP, your grandfather-clock system looks like rust.


Other posts:

* [Post]({{< relref "posts/the-wild-chase-for-schema-evolution.md" >}})
* [Post]({{< relref "posts/secure-data-ops-eliminating-sql-injection-with-runner-model" >}})
* [Post]({{< relref "posts/column-lineage-lakehouse-is-a-train-but-business-needs-a-map.md" >}})
* [Post]({{< relref "posts/data-platform-lost-to-excel.md" >}})
* [Post]({{< relref "posts/hypothesis-for-senior-junior-composition.md" >}})
* [Post]({{< relref "posts/rust-packages-free-us-from-python-dependency-babysitting.md" >}})
* [Post]({{< relref "posts/text-to-sql-is-solved-for-nothing.md" >}})
* [Post]({{< relref "posts/data-mesh-data-product-lessons-learned.md" >}})
