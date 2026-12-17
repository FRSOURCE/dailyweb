---
layout: article
title: 'pnpm 12.30 Released with Tooling and Patch Enhancements'
description: 'The latest pnpm release introduces `pnpm add --save-tool`, config-driven security patches, and improved tool isolation.'
photo: 'https://opengraph.githubassets.com/7923f69450074090450d97f9c40cad2b7d49f225f20e506d09a33abd45bab27e/pnpm/pnpm/releases/tag/v12.30.0'
original_url: https://github.com/pnpm/pnpm/releases/tag/v12.30.0
source_name: 'pnpm Releases'
source_author: ''
tags: [nodejs, tooling, release]
significance: 2
---

## Summary & Key Takeaways

- Adds `pnpm add --save-tool` to install packages as isolated command-line tools.
- Allows static distribution of security patches through `configDependencies` in `pnpm-workspace.yaml`.
- Hardens PowerShell command shims and Python interpreter lookups.
- Requires explicit capabilities for permissions.

## Our Commentary

Managing binaries and tools inside a project has always felt a bit messy, so tying tools into dependencies with explicit isolation is a welcome ergonomics win.
