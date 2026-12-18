---
layout: article
title: 'datasette-enrichments-re2 0.2a0 Brings RegEx to SQLite'
description: 'New alpha release of the Datasette re2 enrichment plugin supports WebAssembly via Pyodide and Datasette Agent hints.'
photo: 'https://static.simonwillison.net/static/2026/datasette-enrichments-re2.webp'
original_url: https://simonwillison.net/2026/Dec/17/datasette-enrichments-re2/
source_name: "Simon Willison's Weblog"
source_author: 'Simon Willison'
tags: [python, open-source, wasm]
significance: 1
---

## Summary & Key Takeaways

Runs Google's re2 regular expression transformations against SQLite data.,Adds WebAssembly support via re2-pyodide for client-side execution in Datasette Lite.,Includes integration hints and preview capabilities for Datasette Agent workflows.

## Our Commentary

Bringing fast, safe regular expression processing into browser-based SQLite instances via WebAssembly opens up some remarkably snappy local-first data wrangling.
