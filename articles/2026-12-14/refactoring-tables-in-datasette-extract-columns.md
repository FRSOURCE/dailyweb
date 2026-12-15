---
layout: article
title: 'Refactoring Tables in Datasette with Extract Columns'
description: 'Simon Willison demonstrates a new UI for normalizing tables in Datasette using sqlite-utils.'
photo: 'https://img.youtube.com/vi/Dp9qQLwf_u8/maxresdefault.jpg'
original_url: https://simonwillison.net/2026/Dec/14/refactoring-tables/
source_name: "Simon Willison's Weblog"
source_author: 'Simon Willison'
tags: [tooling, open-source]
significance: 2
---

## Summary & Key Takeaways

- Adds a visual UI to Datasette for denormalizing and splitting table columns.
- Leverages the underlying sqlite-utils column extraction mechanism.
- Simplifies foreign key relationship creation for messy datasets.

## Our Commentary

Data cleaning usually makes us want to stare at a blank wall for an hour, but Simon's UI additions for SQLite make schema refactoring look almost therapeutic. Small ergonomic wins in developer tools are always worth celebrating.
