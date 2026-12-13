---
title: "[bojemoi] feat(steering): update stack to phase6 dual steering server"
date: 2026-12-13T22:31:56+01:00
draft: false
tags: ["commit", "bojemoi", "main"]
categories: ["Git Activity"]
summary: "Commit ce2d8fb par grafana-watcher dans bojemoi"
author: "grafana-watcher"
---

## Commit `ce2d8fb`

| | |
|---|---|
| **Repository** | bojemoi |
| **Branch** | `main` |
| **Author** | grafana-watcher |
| **Hash** | `ce2d8fb8ffce35fded208562d064cab8cd231192` |


### Description

52-service-steering.yml: phase4_server → phase6_server with dual hooks
  --layer-exploit 25 --alpha-exploit 20 (exploit direction)
  --layer-refusal 20 --alpha-refusal 100 (refusal suppression)

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>

### Files Changed

```
M	stack/52-service-steering.yml
```

### Diff Summary

```
 stack/52-service-steering.yml | 17 ++++++++++++-----
 1 file changed, 12 insertions(+), 5 deletions(-)
```
