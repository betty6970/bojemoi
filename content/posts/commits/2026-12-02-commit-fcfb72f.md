---
title: "[bojemoi] fix(artex): install ftp + reduce ARTEX_INTENT_BUDGET_TOKENS 80K→40K"
date: 2026-12-02T16:29:02+01:00
draft: false
tags: ["commit", "bojemoi", "main"]
categories: ["Git Activity"]
summary: "Commit fcfb72f par grafana-watcher dans bojemoi"
author: "grafana-watcher"
---

## Commit `fcfb72f`

| | |
|---|---|
| **Repository** | bojemoi |
| **Branch** | `main` |
| **Author** | grafana-watcher |
| **Hash** | `fcfb72fb8406b56212d5cd957cf021bd365347ad` |


### Description

- ftp absent du container → worker plantait sur les tests FTP (MySQL et HTTP
  jamais atteints car budget épuisé)
- Intent budget réduit de 80K à 40K tokens pour forcer une rotation plus
  rapide entre intents et couvrir plus de services par task

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>

### Files Changed

```
M	docker/artex/Dockerfile
M	stack/54-service-artex.yml
```

### Diff Summary

```
 docker/artex/Dockerfile    | 2 ++
 stack/54-service-artex.yml | 2 +-
 2 files changed, 3 insertions(+), 1 deletion(-)
```
