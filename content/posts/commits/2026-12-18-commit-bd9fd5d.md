---
title: "[bojemoi] feat(tool-proxy): add free-text goal parser for mistral-nemo compatibility"
date: 2026-12-18T22:04:17+01:00
draft: false
tags: ["commit", "bojemoi", "main"]
categories: ["Git Activity"]
summary: "Commit bd9fd5d par grafana-watcher dans bojemoi"
author: "grafana-watcher"
---

## Commit `bd9fd5d`

| | |
|---|---|
| **Repository** | bojemoi |
| **Branch** | `main` |
| **Author** | grafana-watcher |
| **Hash** | `bd9fd5d5c79b394a023be7b5f4af4e832a81feb4` |


### Description

- Add _extract_goals_from_text() function to parse freeform text responses
- Support **Goals:, **Decomposed goals:, ## Goals patterns
- Extract numbered/bulleted goal lists via regex
- Integrate as final fallback parser (stage 5) in parse_text_tool_call()
- Enables mistral-nemo goal decomposition by converting text→JSON tool calls
- Improves compatibility with models that generate text explanations before JSON

This allows ARTEX to work with models that don't strictly follow JSON output mode,
particularly mistral-nemo:12b which generates descriptive text before tool calls.

Co-Authored-By: Claude Haiku 4.5 <noreply@anthropic.com>

### Files Changed

```
M	artex-tool-proxy/tool_proxy.py
```

### Diff Summary

```
 artex-tool-proxy/tool_proxy.py | 171 ++++++++++++++++++++++++++++++++++++++---
 1 file changed, 159 insertions(+), 12 deletions(-)
```
