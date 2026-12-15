---
layout: article
title: 'Rollup v4.71.1'
description: 'Rollup v4.71.1 fixes double-declarations, BigInt side effects, and AMD module ID escaping.'
photo: 'https://opengraph.githubassets.com/d572dd00a6f2bb75d8fff840e377a06c11bd2ae947a4df2d23e3b1e55a523f87/rollup/rollup/releases/tag/v4.71.1'
original_url: https://github.com/rollup/rollup/releases/tag/v4.71.1
source_name: 'Rollup Releases'
source_author: ''
tags: [tooling, release]
significance: 1
---

## Summary & Key Takeaways

- Prevents accidental double-declarations from unused anonymous classes with side effects.
- Retains unary plus on BigInt literals to correctly trigger TypeErrors.
- Ensures AMD and SystemJS module IDs are properly escaped in generated code.

## Our Commentary

Small bundler fixes keep the wheels turning without breaking a sweat. We appreciate the careful handling of edge cases like BigInt side effects, even if it's strictly routine maintenance.
