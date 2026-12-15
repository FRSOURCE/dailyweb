---
layout: article
title: 'sqlite-utils v4.4'
description: 'sqlite-utils 4.4 adds before_swap callback hooks to table transformations and extractions.'
photo: 'https://picsum.photos/id/360/800/450'
original_url: https://simonwillison.net/2026/Dec/14/sqlite-utils/
source_name: "Simon Willison's Weblog"
source_author: 'Simon Willison'
tags: [tooling, open-source, release]
significance: 2
---

## Summary & Key Takeaways

- Introduces before_swap callbacks for table.transform() and table.extract().
- Allows inspection and modification of replacement tables post-copy before swapping.
- Features edge-case implementations suggested by AI coding assistants.

## Our Commentary

A tiny, perfectly formed release for SQLite tinkerers. Getting a clean hook right before a table swap feels like the kind of thoughtful API design that saves three hours of debugging on a random Tuesday.
