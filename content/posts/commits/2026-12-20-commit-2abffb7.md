---
title: "[bojemoi] feat(artex): enable automatic update check at startup"
date: 2026-12-20T23:01:50+01:00
draft: false
tags: ["commit", "bojemoi", "main"]
categories: ["Git Activity"]
summary: "Commit 2abffb7 par grafana-watcher dans bojemoi"
author: "grafana-watcher"
---

## Commit `2abffb7`

| | |
|---|---|
| **Repository** | bojemoi |
| **Branch** | `main` |
| **Author** | grafana-watcher |
| **Hash** | `2abffb7e207e22f8f465375d132722a370cd896c` |


### Description

Enable ARTEX_UPDATE_CHECK=1 to check GitHub Releases for new versions on startup (cached 1x per 24h). Displays dismissible notification in UI if newer version available.

Co-Authored-By: Claude Haiku 4.5 <noreply@anthropic.com>

### Files Changed

```
M	stack/54-service-artex.yml
```

### Diff Summary

```
 stack/54-service-artex.yml | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```
