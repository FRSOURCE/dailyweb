---
layout: article
title: 'Datasette 1.0a49 Adds Column Extraction and Permission Debugging'
description: 'The latest alpha release of Datasette introduces data extraction workflows, an updated API explorer, and granular permission tracing.'
photo: 'https://picsum.photos/id/423/800/450'
original_url: https://simonwillison.net/2026/Dec/16/datasette/
source_name: "Simon Willison's Weblog"
source_author: 'Simon Willison'
tags: [python, database, release]
significance: 2
---

## Summary & Key Takeaways

- Datasette 1.0a49 introduces automated column extraction to separate tables via foreign keys.
- Adds a built-in API explorer for testing queries directly in the browser.
- Implements a permission-tracking system to record and debug the last 200 checks.
- Introduces `request_permission_checks()` hooks for custom plugin auditing.

## Our Commentary

Simon Willison's iterative release cadence is a masterclass in building developer tools in public. Column extraction alone solves so many messy SQLite normalization headaches without forcing you to write tedious migration scripts.
