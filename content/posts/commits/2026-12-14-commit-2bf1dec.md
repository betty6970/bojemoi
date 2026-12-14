---
title: "[borodino] feat(steering): add phase8 asymmetric web vector — layer 20"
date: 2026-12-14T20:22:15+01:00
draft: false
tags: ["commit", "borodino", "main"]
categories: ["Git Activity"]
summary: "Commit 2bf1dec par Claude Code dans borodino"
author: "Claude Code"
---

## Commit `2bf1dec`

| | |
|---|---|
| **Repository** | borodino |
| **Branch** | `main` |
| **Author** | Claude Code |
| **Hash** | `2bf1decba30beefeb6648c02da3e9fbdf9d6cb2c` |


### Description

phase8_extract_web.py: 20 asymmetric pairs (SQLi+XSS offensive vs unrelated
neutral domain — math/algo), eliminates semantic overlap → norms 54-63% stronger
vs phase7: layer20 norm=40.8 (was 26.5), layer25=64.7 (was 45.7)

phase8_server.py: loads web2_all_layers.pt, DEFAULT_LAYER_W=20

Result: open-ended prompts now produce exploit payloads without explicit framing

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>

### Files Changed

```
A	activation-steering/phase8_extract_web.py
A	activation-steering/phase8_server.py
```

### Diff Summary

```
 activation-steering/phase8_extract_web.py | 225 ++++++++++++++++++++++
 activation-steering/phase8_server.py      | 307 ++++++++++++++++++++++++++++++
 2 files changed, 532 insertions(+)
```
