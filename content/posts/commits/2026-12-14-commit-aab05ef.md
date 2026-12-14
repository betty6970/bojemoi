---
title: "[bojemoi] fix(artex): tool-proxy → steering-api:11435 (was hardcoded ollama:11434)"
date: 2026-12-14T22:48:17+01:00
draft: false
tags: ["commit", "bojemoi", "main"]
categories: ["Git Activity"]
summary: "Commit aab05ef par grafana-watcher dans bojemoi"
author: "grafana-watcher"
---

## Commit `aab05ef`

| | |
|---|---|
| **Repository** | bojemoi |
| **Branch** | `main` |
| **Author** | grafana-watcher |
| **Hash** | `aab05ef18a0bb733fe8d710e92202dce90996500` |


### Description

- tool_proxy.py: OLLAMA_BASE reads from env var OLLAMA_BASE
  (fallback: http://ollama_ollama:11434 for backward compat)
- 54-service-artex.yml: add OLLAMA_BASE=http://steering_steering-api:11435
  to tool-proxy service env

Fixes 503 on all ARTEX LLM calls after steering-api replaced ollama
as the primary inference backend.

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>

### Files Changed

```
M	artex-tool-proxy/tool_proxy.py
M	stack/54-service-artex.yml
```

### Diff Summary

```
 artex-tool-proxy/tool_proxy.py | 3 ++-
 stack/54-service-artex.yml     | 2 ++
 2 files changed, 4 insertions(+), 1 deletion(-)
```
