---
layout: article
title: 'Safari 27.3 Introduces Threaded Animations for Smooth Rendering'
description: 'Safari 27.3 updates WebKit to execute CSS animations, transitions, and the Web Animations API on background threads.'
photo: 'https://webkit.org/wp-content/themes/webkit/images/preview-card.jpg'
original_url: https://webkit.org/blog/18684/threaded-animations-in-safari-27-3/
source_name: 'WebKit Blog'
source_author: ''
tags: [browser, web-platform, performance, release]
significance: 3
---

## Summary & Key Takeaways

WebKit shifts CSS animations, transitions, and Web Animations API execution to background threads.,Drastically reduces main-thread jank during heavy JavaScript execution.,Brings Safari's rendering performance more closely in line with off-main-thread expectations.,Part of a massive feature push for Safari's end-of-year browser release cycle.

## Our Commentary

Threaded animations are a massive win for mobile web performance. Watching smooth CSS transitions survive a heavy main-thread JavaScript garbage collection freeze feels like magic.
