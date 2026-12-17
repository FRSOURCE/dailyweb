---
layout: article
title: 'Rollup v5.0.0 Released'
description: 'Rollup 5 lands with bumped Node.js requirements, breaking changes to manual chunks, and default shifts for import attributes.'
photo: 'https://opengraph.githubassets.com/50647cb919e93165a7558ec7a969043b96e1057b5f6fbd07dd48b98203fb5497/rollup/rollup/releases/tag/v5.0.0'
original_url: https://github.com/rollup/rollup/releases/tag/v5.0.0
source_name: 'Rollup Releases'
source_author: ''
tags: [tooling, build-tools, release]
significance: 3
---

## Summary & Key Takeaways

- Requires Node.js 22.22.0 or higher due to bundled chokidar updates.
- TypeScript users must install @types/node as types now reference Node's Buffer.
- Manual chunks no longer automatically absorb full transitive dependency subtrees.
- Import attributes are now strictly part of module identity, removing previous warnings.
- The output.importAttributesKey option now defaults to "with" instead of "assert".

## Our Commentary

Major bundler bumps always give me a mild sense of dread, but cleaning up import attributes and chunk handling makes sense. I'm just tired of updating Node versions every time a dependency decides to move forward. At least it's finally happening.
