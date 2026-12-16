---
layout: article
title: 'Nuxt 5.0.0-Alpha.0 Arrives With Decoupled Nitro v3 Support'
description: 'The first alpha release of Nuxt 5 is now available for early testing, featuring optional Nitro v3 server integration and cleaner dependency management.'
photo: 'https://opengraph.githubassets.com/6737670251f0b8769b86e647d4e9c2cf01ba3093a8e5b5ebc660c5d3bd59a5be/nuxt/nuxt/releases/tag/v5.0.0-alpha.0'
original_url: https://github.com/nuxt/nuxt/releases/tag/v5.0.0-alpha.0
source_name: 'Nuxt Releases'
source_author: ''
tags: [framework, vue, release]
significance: 3
---

## Summary & Key Takeaways

- Nuxt 5.0.0-alpha.0 is now available for early adopter testing.
- Introduces a decoupled approach where Nitro v3 is installed as an optional peer dependency.
- Removes a long list of deprecated options and legacy APIs.
- Projects already running on Nuxt 4.7 with `compatibilityVersion: 5` require minimal migration effort.
- Benchmarks show significant performance gains when pairing the framework with Nitro v3.

## Our Commentary

There is something refreshing about a framework dropping heavy-handed default dependencies. Letting developers opt into Nitro v3 on their own terms makes total sense here. If your codebase is already clean, the upgrade path doesn't feel like a complete rewrite.
