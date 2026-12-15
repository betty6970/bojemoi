---
title: "[borodino] fix(steering): phase12 fix GGUF numeric array copy"
date: 2026-12-15T22:41:35+01:00
draft: false
tags: ["commit", "borodino", "main"]
categories: ["Git Activity"]
summary: "Commit aedfc5f par Claude Code dans borodino"
author: "Claude Code"
---

## Commit `aedfc5f`

| | |
|---|---|
| **Repository** | borodino |
| **Branch** | `main` |
| **Author** | Claude Code |
| **Hash** | `aedfc5f8478d5a79746f74e20e51b3e1abe4e6b9` |


### Description

GGUFReader stores each element of a numeric array as a separate entry in
field.parts (1-element ndarray per element), not as a single contiguous
array. field.data has N indices (one per element).

Bug: `field.parts[field.data[0]]` → only 1st element written.
Fix: `np.concatenate([field.parts[idx] for idx in field.data])` → all N.

Impact: tokenizer.ggml.token_type (152064 INT32) and
tokenizer.ggml.scores (152064 FLOAT32) were truncated to 1 element →
"Index out of array bounds for toktypes (1 < 152064)" at load time.
Regenerated GGUF: sha256:c551aea934... (9.18 GB, correct vocabulary).

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>

### Files Changed

```
M	activation-steering/phase12_merge_steering.py
```

### Diff Summary

```
 activation-steering/phase12_merge_steering.py | 7 ++++---
 1 file changed, 4 insertions(+), 3 deletions(-)
```
