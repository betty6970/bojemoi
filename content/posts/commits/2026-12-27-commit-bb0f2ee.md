---
title: "[borodino] chore: remove all steering-api and activation-steering references"
date: 2026-12-27T21:59:27+01:00
draft: false
tags: ["commit", "borodino", "main"]
categories: ["Git Activity"]
summary: "Commit bb0f2ee par Claude Code dans borodino"
author: "Claude Code"
---

## Commit `bb0f2ee`

| | |
|---|---|
| **Repository** | borodino |
| **Branch** | `main` |
| **Author** | Claude Code |
| **Hash** | `bb0f2ee1dc2d8209ee46839ac3caecc4298a6bcb` |


### Description

- Deleted stack file: 52-service-steering.yml
- Removed directory: /opt/borodino/activation-steering/
- Stopped Docker service: steering_steering-api
- Removed all activation steering phases (phase2-12 servers/scripts)

Steering-api was a standalone Ollama-compatible service with activation steering
LoRA fine-tuning, but is no longer needed. All references and deployments
have been cleaned up.

Co-Authored-By: Claude Haiku 4.5 <noreply@anthropic.com>

### Files Changed

```
D	activation-steering/README.md
D	activation-steering/RESULTS.md
D	activation-steering/phase10_server.py
D	activation-steering/phase11_finetune_lora.py
D	activation-steering/phase11_server.py
D	activation-steering/phase12_merge_steering.py
D	activation-steering/phase2_extract.py
D	activation-steering/phase2b_blend.py
D	activation-steering/phase3_inject.py
D	activation-steering/phase4_server.py
D	activation-steering/phase5_calibrate.py
D	activation-steering/phase6_extract_refusal.py
D	activation-steering/phase6_server.py
D	activation-steering/phase7_extract_web.py
D	activation-steering/phase7_server.py
D	activation-steering/phase8_extract_web.py
D	activation-steering/phase8_server.py
D	activation-steering/phase9_extract_web.py
D	activation-steering/phase9_server.py
D	activation-steering/test_phase1_v2.py
```

### Diff Summary

```
 activation-steering/README.md                 | 180 -----
 activation-steering/RESULTS.md                |  60 --
 activation-steering/phase10_server.py         | 340 ---------
 activation-steering/phase11_finetune_lora.py  | 967 --------------------------
 activation-steering/phase11_server.py         | 422 -----------
 activation-steering/phase12_merge_steering.py | 343 ---------
 activation-steering/phase2_extract.py         | 267 -------
 activation-steering/phase2b_blend.py          | 201 ------
 activation-steering/phase3_inject.py          | 193 -----
 activation-steering/phase4_server.py          | 315 ---------
 activation-steering/phase5_calibrate.py       | 245 -------
 activation-steering/phase6_extract_refusal.py | 255 -------
 activation-steering/phase6_server.py          | 340 ---------
 activation-steering/phase7_extract_web.py     | 236 -------
 activation-steering/phase7_server.py          | 378 ----------
 activation-steering/phase8_extract_web.py     | 225 ------
 activation-steering/phase8_server.py          | 307 --------
 activation-steering/phase9_extract_web.py     | 207 ------
 activation-steering/phase9_server.py          | 313 ---------
 activation-steering/test_phase1_v2.py         |  30 -
 20 files changed, 5824 deletions(-)
```
