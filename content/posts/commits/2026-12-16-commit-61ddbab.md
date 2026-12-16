---
title: "[bojemoi] feat: fix tool-proxy nudging + add pwd_generator plugin + switch ARTEX to 20k model"
date: 2026-12-16T14:21:06+01:00
draft: false
tags: ["commit", "bojemoi", "main"]
categories: ["Git Activity"]
summary: "Commit 61ddbab par grafana-watcher dans bojemoi"
author: "grafana-watcher"
---

## Commit `61ddbab`

| | |
|---|---|
| **Repository** | bojemoi |
| **Branch** | `main` |
| **Author** | grafana-watcher |
| **Hash** | `61ddbab732eff058065f44c7204e35ff6354cde0` |


### Description

- tool_proxy.py: replace context-growing nudge with system message injection
  (avoid preamble accumulation that caused infinite nudging loops with steered model)
- pwd_generator.py: new MyAI plugin for LLM-based contextual password generation
  (generates 25 target-specific candidates via qwen2.5-coder:14b-20k)
- 54-service-artex.yml: revert ARTEX default model to qwen2.5-coder:14b-20k
  (steered model causes nudging loops in agent loop, use for direct gen only)

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>

### Files Changed

```
M	artex-tool-proxy/tool_proxy.py
M	stack/54-service-artex.yml
A	volumes/myai-plugins/pwd_generator.py
```

### Diff Summary

```
 artex-tool-proxy/tool_proxy.py        |  24 ++--
 stack/54-service-artex.yml            |   2 +-
 volumes/myai-plugins/pwd_generator.py | 209 ++++++++++++++++++++++++++++++++++
 3 files changed, 224 insertions(+), 11 deletions(-)
```
