---
title: "[bojemoi] fix(grafana): filter llm_usage errors from ARTEX latency/token panels"
date: 2026-11-29T14:51:46+01:00
draft: false
tags: ["commit", "bojemoi", "main"]
categories: ["Git Activity"]
summary: "Commit bdb6fb0 par grafana-watcher dans bojemoi"
author: "grafana-watcher"
---

## Commit `bdb6fb0`

| | |
|---|---|
| **Repository** | bojemoi |
| **Branch** | `main` |
| **Author** | grafana-watcher |
| **Hash** | `bdb6fb0a4fba7fd6bd11f452c1f8107a58182c27` |


### Description

Toutes les métriques LLM (latence, tokens, timeseries) filtrent désormais
WHERE status = 'ok' pour exclure les erreurs (circuit breaker 0ms + timeouts
~1500s) qui faussaient la moyenne (577s → 182s sur les appels récents).

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>

### Files Changed

```
M	volumes/grafana/dashboards/artex.json
```

### Diff Summary

```
 volumes/grafana/dashboards/artex.json | 8 ++++----
 1 file changed, 4 insertions(+), 4 deletions(-)
```
