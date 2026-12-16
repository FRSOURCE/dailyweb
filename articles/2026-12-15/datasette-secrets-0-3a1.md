---
layout: article
title: 'Datasette-Secrets 0.3a1 Released'
description: 'An update to the Datasette secrets plugin featuring improved UI and encrypted internal database storage for API keys.'
photo: 'https://picsum.photos/id/770/800/450'
original_url: https://simonwillison.net/2026/Dec/15/datasette-secrets/
source_name: "Simon Willison's Weblog"
source_author: 'Simon Willison'
tags: [python, open-source, release]
significance: 1
---

## Summary & Key Takeaways

- Manages API keys and sensitive credentials directly inside Datasette instances.
- Stores values securely as encrypted entries within the internal SQLite database.
- Upgrades the administrative UI and resolves minor underlying bugs.

## Our Commentary

Managing configuration secrets across local tools and lightweight deployments can be surprisingly annoying. Keeping encrypted keys right inside the SQLite file keeps self-hosted dashboards neat and self-contained.
