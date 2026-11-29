---
title: "ARTEX — Architecture du framework de pentest autonome IA"
date: 2026-11-29T14:00:00+00:00
lastmod: 2026-11-29T14:00:00+00:00
draft: false
tags: ["artex", "ai", "pentest", "red-team", "cybersecurity", "llm", "autonomous-agent", "docker", "homelab", "build-in-public", "french-tech"]
summary: "Architecture complète d'ARTEX : framework autonome de test d'intrusion dopé à l'IA — planner/worker graph, tool calls natifs, circuit breaker LLM, et notre déploiement Bojemoi avec tool-proxy Qwen 2.5."
description: "ARTEX est une plateforme autonome de pentest multi-agents écrite en Go, publiée en open source (AGPL-3.0) en juillet 2026. Ce document détaille son architecture interne (planner, workers, exploration graph), sa configuration sur Bojemoi Lab (Qwen 2.5 Coder via tool-proxy), et un résumé de l'article d'analyse d'IT-Connect."
author: "Bojemoi"
ShowToc: true
ShowReadingTime: true
---

ARTEX est un framework de pentest autonome propulsé par un LLM. Il décompose un objectif de haut niveau en tâches atomiques, les exécute avec de vrais outils offensifs, et adapte le plan en temps réel selon les résultats — sans intervention humaine.

Ce document retrace son architecture interne, son contexte (alerte FBI, usage étatique), et notre déploiement sur Bojemoi Lab avec `qwen2.5-coder:14b` via un proxy de conversion de tool calls.

---

## Résumé de l'article IT-Connect — "J'ai testé ARTEX, ce framework offensif IA redouté par le FBI"

> *Mickael Dorigny, IT-Connect — 23 novembre 2026 — 5 652 mots*

### Qu'est-ce qu'ARTEX ?

ARTEX (nom complet non publié) est une **plateforme autonome de test d'intrusion multi-agents**, écrite en **Go**, publiée en open source sous licence **AGPL-3.0** en juillet 2026 sur GitHub par un développeur chinois connu sous le pseudonyme **Autumn-27**.

Concrètement : un **binaire unique Go** embarquant une interface web **Next.js** et une base de données **PostgreSQL**, déployable en auto-hébergé. L'outil n'embarque pas son propre modèle IA : il s'intègre à des **fournisseurs LLM externes via des profils** (Claude, GPT, DeepSeek, Kimi, Grok, modèles locaux).

### Framework vs chatbot : la distinction clé

Un LLM nu, même spécialisé offensif, **conseille mais n'agit pas**. Il fournit des commandes, l'opérateur les exécute.

ARTEX **orchestre et exécute** : reconnaissance → scan → exploitation → post-exploitation s'enchaînent dans une **boucle autonome**, avec un contexte persistant d'une étape à l'autre et des preuves collectées au fil de l'eau.

> "Le framework fournit les mains (outils, exécution de commandes, preuves traçables), le LLM fournit le cerveau (planification, adaptation, choix des techniques)."

Un seul opérateur peut ainsi piloter **plusieurs campagnes en parallèle** depuis un seul contrôleur.

### Les garde-fous : présents, non appliqués techniquement

ARTEX embarque des garde-fous documentés :
- **Scope rules** (règles de périmètre)
- **Approval gates** (stops d'approbation)
- **Budgets** (tokens, tours)

Mais le **CERT-EU précise** : *"there is no hard technical enforcement"* — aucune application technique stricte. Les limites reposent sur la configuration utilisateur et sur le modèle lui-même. Un opérateur malveillant les désactive purement et simplement.

### Chronologie : de l'open source à l'arme étatique

| Date | Événement |
|------|-----------|
| Juillet 2026 | Publication open source ARTEX (AGPL-3.0, GitHub) par Autumn-27 |
| Août 2026 | Premiers usages malveillants — attaques contre banques sud-coréennes |
| 7 oct. 2026 | CrowdStrike attribue à un acteur chinois (26 ans) 9 banques sud-coréennes ciblées, 67 000 données exfiltrées |
| 8 oct. 2026 | Autumn-27 ferme le dépôt et passe en closed source |
| 17 oct. 2026 | Début campagne **VAPOR PANDA** : 200+ orgs, 14 pays, depuis un seul contrôleur ARTEX |
| 29 oct. 2026 | CrowdStrike confirme 9 post-exploitations, backdoor **BLOODALCHEMY** |
| 5 nov. 2026 | CERT-EU + Check Point : **1 608 consoles ARTEX publiquement exposées**, 10 BDD entièrement accessibles |
| 13 nov. 2026 | **Alerte FBI FLASH-20261113-001** : 1 600+ consoles, intrusions en **moins de 3 heures** |
| 19 nov. 2026 | Commission européenne : cyberattaque assistée IA en octobre (ARTEX suspecté) |

VAPOR PANDA : ministères des Affaires étrangères (Amérique latine, Europe, Asie, Moyen-Orient), secteurs pharma, semi-conducteurs, défense, nucléaire, télécoms. **1,4 milliard de tokens** consommés pour une seule intrusion. Les garde-fous n'ont tenu qu'avec **Claude Opus 5.5** — l'acteur a ensuite basculé sur des modèles chinois plus permissifs.

### Le fork BaaRai

Le **fork BaaRai/ARTEX**, créé le 8 octobre 2026 (jour du retrait), se présente comme une **traduction anglaise enrichie** d'ARTEX. Il est toujours en ligne au 20 novembre 2026 avec **12 566 étoiles et 5 008 forks**. C'est ce fork qui contient le plus de **skills additionnels** (non présents dans l'original). Plus de 1 150 dépôts GitHub portent le nom ARTEX.

Le retrait du dépôt original ne change rien : le code publié sous AGPL-3.0 **reste libre de circuler, forké et modifié**.

### Évaluation de l'auteur

> "ARTEX n'est pas une baguette magique par défaut. Il lui faut une personnalisation avancée, faite par des experts, pour être efficace. Le framework, par contre, **industrialise une méthodologie d'attaque** : une fois configuré, les agents sont autonomes et peuvent agir rapidement sur de nombreuses cibles."

L'auteur compare ARTEX à **pentAGI** (projet similaire, encore en ligne) et note que c'est l'**orchestrateur** qui constitue l'apport principal — pas les skills par défaut.

---

## Architecture interne ARTEX

### Vue d'ensemble

```
┌─────────────────────────────────────────────────────────────────┐
│                      Interface Web (Next.js)                     │
│                     API REST :8787  ·  Proxy :8788               │
└──────────────────────────┬──────────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────────┐
│                        ARTEX Core (Go)                           │
│                                                                  │
│  ┌──────────────┐    ┌──────────────────────────────────────┐   │
│  │   Planner    │    │              Workers (N)              │   │
│  │              │    │                                       │   │
│  │ set_goals    │    │  claim intent → LLM call → tool call  │   │
│  │ set_constraints│  │  Bash / ingest_scan / record_fact /   │   │
│  │ add_task_scope│   │  add_intent / TaskOutput / ...        │   │
│  │ add_intent   │    │                                       │   │
│  └──────┬───────┘    └──────────────────┬────────────────────┘  │
│         │                               │                        │
│  ┌──────▼───────────────────────────────▼──────────────────┐    │
│  │            Exploration Graph (PostgreSQL)                │    │
│  │                                                         │    │
│  │  Nodes : intent · fact · goal · hint · asset            │    │
│  │  States : open → running → done / blocked               │    │
│  │  Edges : parenté, dépendances                           │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
│  ┌────────────────────────────────────────────────────────┐     │
│  │            Findings DB (PostgreSQL)                    │     │
│  │  id · task_id · severity · vulnclass · evidence ·     │     │
│  │  poe_level · verification_status                      │     │
│  └────────────────────────────────────────────────────────┘     │
└─────────────────────────────────────────────────────────────────┘
```

### Planner

Le **planner** est un agent LLM qui se déclenche à chaque nouveau nœud du graph (trigger `edge`). Il :

1. Analyse l'état courant du graph (faits, assets, contraintes, objectifs)
2. Décompose en **intentions** (`add_intent`) avec priorité et asset_ids
3. Configure le périmètre et les règles de la tâche :
   - `add_task_scope` — IPs/domaines autorisés
   - `set_goals` — liste des objectifs mesurables
   - `set_constraints` — règles allow/deny (ex: "No port scanning", "No brute force")

### Workers

Chaque **worker** tourne en boucle :

1. `claim intent` — sélectionne un intent ouvert
2. Appel LLM avec le contexte complet (objectif, contraintes, faits, outils disponibles)
3. Exécution du **tool call** retourné
4. Résultat injecté dans la conversation → nouvel appel LLM → ...
5. `intent finished` — écrit en DB : facts, assets, findings

**Tools disponibles pour le worker :**

| Tool | Description |
|------|-------------|
| `Bash` | Exécution de commandes shell (nmap, curl, hydra...) — async |
| `TaskOutput` | Attend le résultat d'une commande async (polling avec timeout) |
| `ingest_scan_output` | Ingère un fichier de résultats (nmap-xml, etc.) |
| `record_fact` | Enregistre un fait dans le graph |
| `add_intent` | Crée un sous-intent (le worker peut ré-planifier) |
| `record_coverage` | Marque une surface couverte |
| `list_findings` | Consulte les findings existants |
| `graph_overview` | Vue synthétique du graph d'exploration |
| `list_goals` | Consulte les objectifs et leur état |
| `list_facts` | Consulte les faits enregistrés |

### Flow d'exécution type

```
Objectif → "Port scan complet + énumération services + CVEs"
     │
     ▼
Planner
  ├── set_constraints  → {"no information gathering", "no brute force"}
  ├── add_task_scope   → {"kind": "ip", "value": "X.X.X.X"}
  ├── set_goals        → ["Enumerate services", "Test default creds", ...]
  └── add_intent       → intent #N (port scan initial)
     │
     ▼
Worker claim intent #N
  ├── LLM → Bash({"command": "nmap -T3 -sS X.X.X.X -oX scan.xml"})
  ├── Bash exécuté async → task_id="task_1"
  ├── LLM → TaskOutput({"task_id": "task_1", "timeout_ms": 60000})
  │         [attend résultat ou retente]
  ├── LLM → ingest_scan_output({"format": "nmap-xml", "path": "scan.xml"})
  ├── LLM → record_fact({"summary": "8 ports ouverts détectés"})
  └── intent finished → facts=2, assets=9, findings=0
     │
     ▼
Planner (re-déclenché par nouveaux assets)
  └── add_intent × N → une intention par service découvert
     │
     ▼
Worker claim intent #N+1
  ├── LLM → Bash({"command": "nmap -sV -sC -p 80,443 X.X.X.X"})
  └── ...
```

### Circuit Breaker LLM

ARTEX implémente un **circuit breaker** sur chaque profil LLM :

- Seuil : N erreurs consécutives (503, timeout)
- État **open** : LLM bloqué jusqu'à `open_until` timestamp
- Reset automatique après expiration
- Observable via `llm_profile_health` table (fails, trips, open_until)

Sous Ollama (1 slot GPU), 19 tâches simultanées saturent immédiatement la queue → 503 × N → circuit ouvert → toute la pipeline bloquée. **Mitigation** : `workers=1`, `task_concurrency_limit=1`.

### Base de données ARTEX (PostgreSQL)

Tables clés :

| Table | Contenu |
|-------|---------|
| `tasks` | Tâches, objectifs, statuts, budgets tokens/tours |
| `exploration_nodes` | Graph d'exploration (intent, fact, goal, hint) |
| `exploration_edges` | Liens parent-enfant entre nodes |
| `findings` | Vulnérabilités découvertes (severity, evidence, poe_level) |
| `task_constraints` | Règles allow/deny par exploration |
| `llm_profiles` | Configuration LLM (model, base_url, context, streaming) |
| `llm_profile_health` | État circuit breaker (fails, trips, open_until) |
| `llm_usage` | Métriques tokens/latence par appel |
| `tool_usage` | Compteurs d'utilisation par outil |
| `assets` | Hosts/services/endpoints découverts |

---

## Déploiement Bojemoi Lab

### Stack Docker Swarm

```
Stack: artex (54-service-artex.yml)
  ├── artex_artex        — plateforme principale (meta-68, workers)
  └── artex_tool-proxy   — proxy conversion tool calls (meta-68, workers)

Stack: borodino
  └── borodino_artex-dispatcher — dispatch cibles MSF DB → ARTEX API
```

### Le problème : Qwen 2.5 Coder génère du texte, pas des tool_calls natifs

ARTEX/norma attend des **`tool_calls` natifs OpenAI** pour continuer la boucle agent. Or `qwen2.5-coder:14b` via Ollama génère les appels en **texte JSON brut** :

```json
{"name": "Bash", "arguments": {"command": "nmap ..."}}
```

Au lieu du format natif :
```json
{"tool_calls": [{"type": "function", "function": {"name": "Bash", "arguments": "..."}}]}
```

### Solution : artex-tool-proxy

Un **proxy FastAPI** (Python, `uvicorn`) placé entre ARTEX et Ollama :

```
ARTEX → POST http://artex_tool-proxy:11435/v1/chat/completions
           ↓
     artex-tool-proxy
       1. Appel Ollama (non-streaming forcé)
       2. Détecte texte JSON dans content :
          - Balises <tool_call>...</tool_call>
          - Blocs ```json ... ```
          - Sous-chaîne {"name": ..., "arguments": ...}
          - Contenu entier comme JSON
       3. Si texte preamble (modèle explique avant d'agir) :
          → nudge : injecte "Please proceed with the tool call now"
          → re-appel Ollama (MAX_RETRIES=2)
       4. Convertit → tool_calls natif OpenAI
           ↓
     Retour à ARTEX avec tool_calls correctement formatés
```

**Formats gérés par le proxy :**

```python
# 1. Balises XML
<tool_call>{"name": "Bash", "arguments": {...}}</tool_call>

# 2. Blocs markdown
```json
{"name": "Bash", "arguments": {...}}
```

# 3. JSON inline dans texte
"I will use Bash to scan...\n\n{\"name\": \"Bash\", \"arguments\": {...}}"

# 4. JSON brut complet
{"name": "Bash", "arguments": {...}}
```

### Configuration ARTEX

```yaml
# 54-service-artex.yml
artex:
  environment:
    ARTEX_LLM_PROVIDER: openai
    ARTEX_LLM_MODEL: qwen2.5-coder:14b-20k
    ARTEX_LLM_BASE_URL: http://artex_tool-proxy:11435/v1
    ARTEX_LLM_API_KEY: ollama
    ARTEX_NOISE_PROFILE: balanced
    ARTEX_TASK_BUDGET_TOKENS: "400000"
    ARTEX_INTENT_BUDGET_TOKENS: "80000"
    ARTEX_TASK_BUDGET_TURNS: "150"
    ARTEX_INTENT_BUDGET_TURNS: "40"
    ARTEX_UNTRUSTED_BOUNDARY: "1"
```

**Settings runtime (via API `PUT /api/settings`)** :

```json
{
  "workers": 1,
  "task_concurrency_enabled": true,
  "task_concurrency_limit": 1,
  "noise_profile": "balanced",
  "llm_record": true
}
```

### Modèle LLM : qwen2.5-coder:14b-20k

Modelfile Ollama (tag custom) :

```
FROM qwen2.5-coder:14b
PARAMETER num_ctx 20000
```

**Pourquoi le modèle standard et non le fine-tune offensif ?**

Le modèle `qwen2.5-coder-exploit:14b` (fine-tuné pour la génération de code offensif) génère des tool calls **moins bien structurés** pour ARTEX — il référençait des fichiers inexistants (`/app/data/tasks/N/i90/payloads/default-creds.txt`) et utilisait des outils inconnus (`Banner Grabbing` au lieu de `Bash`).

Le modèle standard `qwen2.5-coder:14b` génère des commandes valides et des tool calls proprement formés. C'est ce que confirmait le commit original d'ARTEX sur Bojemoi : *"base model generates better structured JSON than exploit-tuned"*.

### artex-dispatcher (borodino stack)

Service Python qui dispatch des cibles depuis la **MSF DB** vers ARTEX en continu :

```
MSF DB (msf.hosts + msf.services)
    │
    ▼  SELECT hosts avec role=web + services exposés + scan_details
artex-dispatcher
    │  concurrency=1, timeout=21600s
    ▼
ARTEX POST /api/tasks
    {"title": "...", "target": "X.X.X.X",
     "goal": "Target: X.X.X.X — [hostname] — role: web\nOpen services:\n  80:http ..."}
    │
    ▼
ARTEX API → task_id
```

---

## Flux de données Bojemoi + ARTEX

```
MSF DB (6.15M hosts)
        │
        ▼
artex-dispatcher  ─── POST /api/tasks ──────────────────→ ARTEX
        (borodino stack)                                      │
                                                              ▼
                                                   Planner (qwen2.5-coder:14b-20k)
                                                   via tool-proxy (:11435)
                                                   via Ollama RTX3060 (:11434)
                                                              │
                                                      set_goals / set_constraints
                                                      add_task_scope / add_intent
                                                              │
                                                              ▼
                                                   Worker (qwen2.5-coder:14b-20k)
                                                              │
                                                   Bash(nmap) → TaskOutput → ingest_scan
                                                   Bash(curl) → record_fact
                                                   Bash(nikto) → add_intent → ...
                                                              │
                                                              ▼
                                                   findings DB (artex.findings)
                                                              │
                                                              ▼
                                                   Grafana dashboard ARTEX
                                                   (findings, tokens, tools, circuit breaker)
```

---

## Observabilité — Dashboard Grafana ARTEX

Dashboard `artex-dashboard` (datasource `PostgreSQL-ARTEX`) :

| Section | Panels |
|---------|--------|
| **Configuration** | LLM model, context window, workers, circuit breaker (trips/fails/open_until) |
| **Règles & Contraintes** | Table `task_constraints` allow/deny en temps réel + profil LLM complet |
| **Tasks & Exploration** | Tasks par statut, goals met/total, intents en vol, graph nodes par état |
| **Findings** | Pie par sévérité, timeline /heure, table derniers findings |
| **LLM Usage** | Tokens input/output / 5min, latence moyenne, total appels |
| **Tool Usage** | Top outils (barchart horizontal), appels / 10min |

---

## État au 29 novembre 2026

| Paramètre | Valeur |
|-----------|--------|
| Framework | ARTEX (fork interne, image `localhost:5000/artex:latest`) |
| LLM | `qwen2.5-coder:14b-20k` (standard, num_ctx=20k) sur RTX 3060 |
| Proxy | `artex-tool-proxy` (FastAPI, `localhost:5000/artex-tool-proxy:latest`) |
| Workers | 1 (task_concurrency_limit=1) |
| Noise profile | balanced |
| Budget task | 400k tokens / 150 tours |
| Budget intent | 80k tokens / 40 tours |
| Dispatcher | `borodino_artex-dispatcher` — MSF DB → ARTEX (concurrency=1) |
| Findings | 0 (stack déployée le 25/11, pipeline stabilisée le 29/11) |

---

## Points d'attention / Lessons learned

**Circuit breaker** : avec Ollama (1 slot GPU) et N tâches simultanées, le circuit breaker se déclenche immédiatement. Solution : `workers=1`, supprimer toutes les tâches existantes avant redémarrage, dispatcher avec concurrency=1.

**JWT reset** : ARTEX génère une nouvelle clé JWT à chaque restart. Le dispatcher doit se ré-authentifier après chaque restart ARTEX (restart du dispatcher suffit).

**Modèle base vs fine-tune** : pour ARTEX, le modèle standard `qwen2.5-coder:14b` génère de meilleurs tool calls que `qwen2.5-coder-exploit:14b`. Le fine-tune offensif est optimisé pour la génération de code/exploit, pas pour le suivi de formats d'API stricts.

**Async tasks** : ARTEX exécute les commandes Bash de manière asynchrone. `TaskOutput(task_id, timeout_ms)` poll le résultat. Un `nmap -sV` sur un réseau lent peut dépasser plusieurs timeouts de 60s avant de terminer.

**Scores de sécurité** : les garde-fous ARTEX (scope rules, budgets) sont configurables mais **non enforced techniquement** — ils dépendent du LLM pour être respectés. Un modèle plus permissif (DeepSeek, modèles locaux sans guardrails) ignorera les constraints.

---

## Références

- [IT-Connect — "J'ai testé ARTEX, ce framework offensif IA redouté par le FBI"](https://www.it-connect.fr/artex-framework-offensif-ia-cest-quoi/) — Mickael Dorigny, 23/11/2026
- [FBI FLASH-20261113-001](https://www.ic3.gov/CSA/2026/261113.pdf) — Alerte flash FBI sur ARTEX
- [CrowdStrike — VAPOR PANDA Uses AI-Driven ARTEX to Scale a Global Espionage Campaign](https://www.crowdstrike.com/en-us/blog/vapor-panda-uses-artex/)
- [CERT-EU — ARTEX Advisory](https://cert.europa.eu/publications/advisories/2026/)
- Fork BaaRai/ARTEX — 12 566 ⭐ · 5 008 forks (20/11/2026)
- Stack Bojemoi : `/opt/bojemoi/stack/54-service-artex.yml`
- Tool-proxy source : `/opt/bojemoi/artex-tool-proxy/tool_proxy.py`
