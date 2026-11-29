---
title: "[bojemoi] fix(artex): retirer traefik-auth du router ARTEX"
date: 2026-11-29T19:03:37+01:00
draft: false
tags: ["commit", "bojemoi", "main"]
categories: ["Git Activity"]
summary: "Commit ec4eb3a par grafana-watcher dans bojemoi"
author: "grafana-watcher"
---

## Commit `ec4eb3a`

| | |
|---|---|
| **Repository** | bojemoi |
| **Branch** | `main` |
| **Author** | grafana-watcher |
| **Hash** | `ec4eb3a5e6b811ef44877ec1da85c13330e143e2` |


### Description

Le Basic Auth Traefik déclenchait une popup à chaque appel API du frontend
Next.js. ARTEX a sa propre auth JWT — traefik-auth est inutile et gênant.

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>

### Files Changed

```
M	stack/54-service-artex.yml
```

### Diff Summary

```
 stack/54-service-artex.yml | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```
