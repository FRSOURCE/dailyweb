---
layout: article
title: 'Recalculating How We Use WebAssembly'
description: 'Sarah Drasner highlights how AI tooling reduces WASM friction and fuels portable sandboxing.'
photo: 'https://picsum.photos/id/784/800/450'
original_url: https://simonwillison.net/2026/Dec/14/sarah-drasner/
source_name: "Simon Willison's Weblog"
source_author: 'Simon Willison'
tags: [wasm, ai, tooling]
significance: 3
---

## Summary & Key Takeaways

- Argues that AI absorbs the toolchain and FFI binding friction that traditionally held teams back from WASM.
- Identifies a massive new demand for fast, portable sandboxes driven by agent workflows.
- Points to edge compute, plugin systems, and multi-client shared logic as prime use cases.

## Our Commentary

When Sarah Drasner tells you to take a fresh look at WebAssembly because AI ate all the annoying boilerplate, you listen. The math on sandboxing agent-generated code changes completely when an LLM writes the complex bindings for you.
