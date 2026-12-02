+++
title = 'Nearly-Best Practices'
date = 2026-12-02T10:00:00+07:00
draft = false
tags = ['data', 'dbt']
+++


# Nearly-Best Practices

Best practices are best most of the time, but bad sometimes.

* Staging models as views and explicit cast on every column.

  This rule fails with JSON strings: the view and each extracted column repeatedly parse the same text and re-scan the table.

* Materialized views for fast automatic updates.

  Complex SQL breaks incremental refresh, and background micro-batch refreshes spike compute.

* 3NF modeling.

  Splitting three bounded address lines address_1, address_2, address_3 into a separate customer_address table adds join complexity for no real benefit.
