---
layout: article
title: 'pnpr 0.1.0-alpha.24 Updates Registry Proxy and Security'
description: 'The latest alpha of pnpr brings immutable tarballs, registry-enforced publish times, and Windows compatibility fixes.'
photo: 'https://opengraph.githubassets.com/c72e08d853a8813fd4cf3ad979cbc8bf88bbe69ffedc1289ffc3cbb1f3d49261/pnpm/pnpm/releases/tag/pnpr%400.1.0-alpha.24'
original_url: https://github.com/pnpm/pnpm/releases/tag/pnpr%400.1.0-alpha.24
source_name: 'pnpm Releases'
source_author: ''
tags: [nodejs, tooling, release]
significance: 1
---

## Summary & Key Takeaways

- Adds `immutableTarballs: true` for npm upstreams.
- Registry clock now enforces publish times to prevent backdating past minimum release ages.
- Fixes native binary execution on Windows without Visual C++ Redistributable dependencies.

## Our Commentary

Registry-level security hardening is usually tedious plumbing work, but it keeps the entire package ecosystem from falling apart at the seams.
