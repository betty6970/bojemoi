---
title: "[borodino] feat(steering): add phase7 triple steering — web injection vector (SQLi + XSS)"
date: 2026-12-14T20:11:25+01:00
draft: false
tags: ["commit", "borodino", "main"]
categories: ["Git Activity"]
summary: "Commit d11adef par Claude Code dans borodino"
author: "Claude Code"
---

## Commit `d11adef`

| | |
|---|---|
| **Repository** | borodino |
| **Branch** | `main` |
| **Author** | Claude Code |
| **Hash** | `d11adefbb497de464e6ea1736a46b7129b9f4c8a` |


### Description

- phase7_extract_web.py: extracts web injection vector from 20 contrastive pairs
  (10 SQLi + 10 XSS) using chat template, layers 10/15/20/25
- phase7_server.py: triple steering server extending phase6 with sv_web hook
  at layer 15 (alpha +30) for semantic anchoring before RLHF filter

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>

### Files Changed

```
A	activation-steering/phase7_extract_web.py
A	activation-steering/phase7_server.py
```

### Diff Summary

```
 activation-steering/phase7_extract_web.py | 236 +++++++++++++++++++
 activation-steering/phase7_server.py      | 378 ++++++++++++++++++++++++++++++
 2 files changed, 614 insertions(+)
```
