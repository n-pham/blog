+++
title = 'ACI Read-Gating Using Views'
date = 2026-12-26T10:00:00+07:00
draft = false
tags = ['data', ]
+++

# ACI Read-Gating Using Views

Delta Lake and BigQuery ensure ACID. Without them, read-gating using views is the closest to ACI for me:

* Consumers read data through views.
* Disconnect active readers, drop views before running pipelines
* Verify that data is consistent and quality checks pass, or fix and re-run.
* Re-create views and re-apply grants at the end.

In practice, new readers get **A**tomicity , **C**onsistency, **I**solation, without **D**urability, which is an acceptable compromise for me.
