+++
title = 'Stop gcloud Security Patching Fatigue'
date = 2026-12-25T10:00:00+07:00
draft = false
tags = ['dbt', 'security', ]
+++

# Stop gcloud Security Patching Fatigue

A common `dbt` pattern is uploading manifest.json and run_results.json to Cloud Storage using `gcloud` CLI (e.g. `gcloud storage cp target/*.json gs://...`).

That pulls an entire CLI ecosystem, bundled runtimes, and transitive packages into production just to ship a few JSON files - leading to more ground for security issues and more frequent patching efforts.

The cleaner pattern is to use a minimal dbt image (Rust-based dbt-oss preferably), build a minimal static uploader binary (in Go or Rust), `COPY --from=...` into the final image.
