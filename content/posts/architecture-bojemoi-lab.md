---
title: "Bojemoi Lab : l'architecture complète d'un homelab offensif/défensif sur Docker Swarm"
date: 2026-03-12T20:00:00+00:00
lastmod: 2026-12-14T00:00:00+00:00
draft: false
tags: ["homelab", "docker", "docker-swarm", "devops", "gitops", "selfhosted", "opensource", "cybersecurity", "infosec", "threat-intelligence", "osint", "machine-learning", "blue-team", "soc", "build-in-public", "french-tech"]
summary: "Tour d'horizon complet de Bojemoi Lab : 2 nœuds Docker Swarm, 50+ services, un pipeline de scan réseau massif, un orchestrateur d'attaque LLM autonome et un stack d'observabilité full."
description: "Architecture détaillée de Bojemoi Lab — cluster Docker Swarm 2 nœuds, pipeline de reconnaissance (nmap → fingerprinting NSE → MyAI orchestrateur LLM), threat intelligence ML, C2 Sliver/MSF, IDS Suricata, honeypot multi-protocole, observabilité Prometheus/Grafana/Loki."
author: "Bojemoi"
ShowToc: true
ShowReadingTime: true
---

J'ai construit Bojemoi Lab brique par brique depuis plusieurs mois. Il est temps de documenter ce que ça donne vraiment — pas juste un composant, mais l'ensemble du système.

Voici l'architecture complète — mise à jour novembre 2026.

---

## Vue d'ensemble

Bojemoi Lab est un cluster **Docker Swarm de 2 nœuds** qui fait tourner en permanence :

- Un **pipeline de reconnaissance réseau** (scan CIDR → fingerprinting → exploitation autonome par LLM)
- Un **orchestrateur d'attaque LLM** (MyAI) qui planifie et exécute des campagnes complètes OSINT → RECON → VULN_SCAN → EXPLOIT → REPORT
- Une **infrastructure C2** (Sliver + Metasploit, relay Fly.io)
- Une **plateforme de threat intelligence** multi-sources (CTI, ML, OSINT, CERT)
- Un **stack défensif** (IDS, WAF, honeypot, règles dynamiques)
- Une **observabilité complète** (métriques GPU/CPU/réseau, logs, GPU monitoring DCGM)
- Des **interfaces de contrôle** (Telegram, MCP Claude, API REST)

Le tout sur des machines physiques à la maison, avec une infrastructure as code complète versionnée sur Gitea.

---

## Infrastructure physique

```
meta-76 (MANAGER)    Intel i9-10900X, 8 cores, 8 GB RAM, Alpine Linux
meta-68 (WORKER)     31.3 GB RAM, RTX 3060 12 GB + T400 4 GB (GPU passthrough XenServer)
```

**Règle de placement :**
- `meta-76` (manager) : PostgreSQL, Prometheus, Grafana, Loki, Traefik, Alertmanager, registry
- `meta-68` (worker) : tout le reste — scanning, LLM, GPU, DefectDojo, C2

**Registry local** : `localhost:5000`. Toutes les images sont buildées et poussées localement avant déploiement.

**Lightsail** (bojemoi.me) : Amazon Linux 2023, eu-central-1. Nginx reverse proxy pour Gitea et le blog Hugo.

---

## GPU — Stack IA locale

meta-68 fait tourner deux instances Ollama en parallèle, une par GPU, plus un serveur de steering sur la RTX 3060 :

| Service | GPU | Modèles | Usage |
|---------|-----|---------|-------|
| `ollama_ollama` | RTX 3060 (12 GB) | qwen2.5-coder-exploit:14b (re-mergé bf16, Q4_K_M) | MyAI orchestrateur principal + Plugin-Forge |
| `steering_steering-api` | RTX 3060 (12 GB) | qwen2.5-coder-exploit:14b + 4 hooks PyTorch + LoRA | Génération offensive (SQLi, XSS) — port 11435 |
| `ollama_ollama-judge` | T400 (4 GB) | qwen2.5:3b | LLM judge (valide outputs MyAI), alert-agent |

`ollama` et `steering-api` **partagent le même GPU** — ils ne peuvent pas charger le modèle simultanément (10,2 GB VRAM sur 12 GB). En production offensive, `ollama` est scale 0 et `steering-api` prend le relais sur port 11435, exposant exactement la même API Ollama (drop-in transparent).

`NVIDIA_VISIBLE_DEVICES` isole chaque container sur son GPU. `KEEP_ALIVE=10m` décharge les modèles après inactivité.

Monitoring GPU : DCGM exporter (métriques `DCGM_FI_DEV_FB_USED`) → Prometheus → Grafana dashboard "Ollama LLM".

---

## Les stacks Docker

### Base — Services partagés (manager)

Le cœur du lab. Tout ce qui est partagé entre les services.

**PostgreSQL** — une seule instance, plusieurs bases :

| Base | Contenu |
|------|---------|
| `msf` | 6,15M hôtes, 6,8M services scannés, ~2,5 GB |
| `myai` | Attacks, findings, embeddings pgvector (384 dims), llm_validations |
| `bojemoi_threat_intel` | IoC classifiés, scores ML, cache OSINT |
| `ip2location` | CIDRs géolocalisés |
| `razvedka` | Mentions hacktivistes |
| `vigie` | Bulletins CERT-FR |

Tuning PG : `shared_buffers=1GB`, `work_mem=32MB`, `max_connections=200`.

**Observabilité :**
- Prometheus — scraping métriques (node, postgres, cadvisor, dcgm-exporter, honeypot, mcp, pentest-exporter)
- Grafana 12 — dashboards provisionnés automatiquement (infra, pentest, LLM, GPU)
- Loki — agrégation logs (tous les services via Alloy)
- Alloy — collecteur unifié pipeline Loki

**Mail :**
- Postfix (SMTP) + Proton Mail Bridge — alertes critiques chiffrées

---

### Boot — Proxy et protection (manager)

- **Traefik** — reverse proxy, TLS automatique, routing vers Lightsail
- **CrowdSec** — WAF collaboratif

---

### Borodino — Pipeline de reconnaissance (workers)

#### ak47 — Scan CIDR massif (15 replicas)

Script ash qui tire un CIDR aléatoire depuis `ip2location` et lance `db_nmap -sS -A -O` via Metasploit. Résultats stockés dans `msf.hosts` / `msf.services`.

#### bm12 — Fingerprinting profond (15 replicas)

Script Python qui sélectionne un hôte non fingerprinté, lance des scripts NSE ciblés selon les services détectés (25 catégories), classifie et enrichit avec des scores OSINT.

#### DefectDojo — Workspace findings

Port 8080 sur meta-68 (`defectdojo-nginx`). Reçoit tous les findings du pipeline. API v2 utilisée par MyAI pour pousser les résultats d'exploitation.

#### dojo-triage — Triage LLM automatique

Service Python qui lit les nouveaux findings DefectDojo et les fait analyser par `qwen2.5:3b` sur `ollama-judge` (T400). Classifie chaque finding en `accepted` / `needs-review` / `false-positive`.

#### dojo-broker — Queue Valkey

Instance Valkey dédiée aux queues pentest et à la communication DefectDojo. Remplace l'ancien Redis générique.

---

### MyAI — Orchestrateur d'attaque LLM autonome

C'est la pièce centrale ajoutée en 2026. Un service FastAPI (`myai_api`, 2 replicas) qui orchestre des campagnes d'attaque complètes de bout en bout.

**Endpoint principal :**
```
POST /attack {"target": "ip", "objective": "full|recon|exploit"}
```

**Flow d'exécution :**

```
OSINT (lookup_ip + plan_attack via phi4)
    ↓
RECON (MSF DB + Nuclei port scan + socket scan)
    ↓
VULN_SCAN (LLM choisit les plugins selon les services détectés)
    ↓
EXPLOIT? (si CVSS suffisant)
    ↓
POST_EXPLOIT? (Sliver beacon)
    ↓
REPORT → DefectDojo
```

**LLM Judge :** chaque décision de phase (plan_attack, decide_vuln_scan) est validée par `qwen2.5:3b` sur `ollama-judge` avant exécution. Fail-open (max 2 retries).

**RAG :** pgvector (`finding_embeddings`) enrichit le prompt avec les findings similaires passés — améliore la pertinence des décisions d'exploitation.

**Plugin system — hot-reload :**

Les plugins sont montés depuis `/opt/bojemoi/volumes/myai-plugins/` (bind-mount meta-68). Auto-sync meta-76→meta-68 via rsync (cron `*/5 * * * *` + git post-commit hook).

Plugins système (built-in) :

| Plugin | Type | Description |
|--------|------|-------------|
| `nuclei` | network | Scan Nuclei via API HTTP |
| `zap` | web | OWASP ZAP spider + active scan |
| `kali` | sandbox | Container Kali (sqlmap, nikto, medusa, hydra) |
| `snmp` | network | Probe SNMP v2c OID sysDescr |
| `impacket` | network | SMB/Kerberos via Impacket |
| `sliver` | post-exploit | Génération + déploiement implants Sliver |
| `php_uaf` | exploit | CVE-2026-109618 PHP 8.3.x OOM longjmp UAF |
| `uzi` | exploit | Metasploit RPC exploitation |

Plugins CVE générés par Plugin-Forge : **33+** (voir section Plugin-Forge ci-dessous).

**ThreadPoolExecutor :** `max_workers=16` (I/O-bound — Ollama HTTP, psycopg2, subprocess). Valeur initiale de 4 causait une famine : les LLM calls (30-60s) saturaient le pool, bloquant même les updates DB (<1ms).

**Campaign dispatcher :**

Service Python (`pentest_campaign-dispatcher`) qui tire des hosts de la MSF DB toutes les 2 minutes et dispatch des attacks sur MyAI, avec tracking de 6 slots concurrents.

---

### C2 — Infrastructure de commande

#### MSF Teamserver

`borodino-msf_msf-teamserver` — Metasploit Framework avec RPC SSL (port 55553) et handler C2 (port 4444). 6 GB RAM.

#### Sliver

C2 framework gRPC. Configurations et implants dans des volumes Docker dédiés. Intégré au plugin `sliver` de MyAI pour le post-exploitation automatisé.

#### Tunnel C2

Chain complète : implant → LHOST=37.16.12.4:443 (Fly.io redirector) → VPN → Traefik:4444 → msf-teamserver.

`lab-tunnel` container sur meta-76 (network_mode:host) maintient le VPN OpenVPN vers bojemoi.me.

---

### Pentest — Services annexes

- **nuclei-api** — API FastAPI wrappant Nuclei. Détecte automatiquement le gateway ProtonVPN pour router les scans anonymisés.
- **zaproxy** — OWASP ZAP 2.x, utilisé par le plugin `zap`
- **wg-gateway** — ProtonVPN WireGuard client (standalone docker-compose, pas Swarm). IP sortante anonymisée pour les scans.

---

### Threat Intelligence (workers)

#### razvedka — Prédiction DDoS

Surveille des canaux Telegram hacktivistes via Telethon. Alerte si buzz DDoS ciblant la France (3 canaux actifs + 5 mentions).

#### vigie — Veille CERT-FR

Scrute les flux RSS ANSSI et croise avec une watchlist de composants du lab. Alerte si un CVE concerne un composant utilisé.

#### alert-agent — Alertes intelligentes

Service Python qui reçoit les alertes Prometheus et les fait analyser par `qwen2.5:3b` sur `ollama-judge` (`LLM_BACKEND=ollama`, T400). Évalue la sévérité dynamiquement et envoie vers `@bojemoi_ptaas` avec emoji contextuel. Backend switchable : `claude` / `kimi` / `ollama`.

#### ml-threat-intel — Scoring ML

API FastAPI classifiant les IoC (malware, C2, phishing, scanner) avec un modèle ML + enrichissement OSINT multi-sources.

---

### Plugin-Forge — Génération autonome de plugins CVE

Service FastAPI (`plugin-forge_plugin-forge`) qui surveille le flux NVD toutes les 6h, génère automatiquement des plugins MyAI pour les nouvelles CVEs via LLM, et les soumet à review via Telegram.

**Pipeline :**

```
NVD API (keywordSearch: php, apache, nginx, wordpress, openssh…)
    ↓
Filtre : CVSS ≥ 7.0, nouvelles CVEs (dédup via DB)
    ↓
PoC fetch (GitHub/exploit-db si disponible)
    ↓
qwen2.5-coder-exploit:14b → génération plugin Python
    ↓
Telegram @bojemoi_ptaas → message avec boutons [✅ Deploy] [❌ Drop]
    ↓
Clic mobile → long-polling asyncio intercepte le callback
    ↓
Deploy : plugin écrit dans /plugins/ + rsync meta-68 (hot-reload MyAI)
```

**Review mobile via Telegram Inline Buttons :**

Le message de notification inclut `InlineKeyboardMarkup`. Un clic sur **[✅ Deploy]** depuis n'importe quel appareil déclenche le déploiement complet + sync meta-68, sans accès terminal. Le message est édité en place pour afficher le résultat (`🚀 Déployé` ou `🗑️ Supprimé`).

Le polling Telegram (`getUpdates` long-polling, timeout=25s) tourne en tâche asyncio background au démarrage du service.

**DB :** table `plugin_forge` dans `myai` — statuts `pending → generating → generated → deployed`, `tg_message_id` pour édition du message.

**Plugins générés à ce jour : 33+** (tous les CVEs score ≥ 7.0 des 7 derniers jours, semaine de novembre 2026).

---

### Steering API — Activation steering sur le LLM offensif

`steering_steering-api` (`52-service-steering.yml`) est un serveur FastAPI Python qui charge `qwen2.5-coder-exploit:14b` directement via `transformers` + `gptqmodel` — pas via Ollama — pour accéder aux tenseurs internes du modèle.

**Problème résolu :** le modèle est fine-tuné sur du contenu offensif, mais son prior d'entraînement (StackOverflow, tutoriels) est massivement défensif pour les domaines web. Sur un prompt open-ended `"write a SQL injection"`, il générait du SQL paramétré. Ce n'est pas un refus — c'est une redirection sémantique silencieuse baked dans les poids.

**Technique — Contrastive Activation Addition (CAA) :**

```
vecteur = mean(activations_offensives) − mean(activations_neutres)
```

Pendant l'inférence, 4 hooks PyTorch modifient les hidden states à deux couches :

```
Prompt encodé
  ├─ [Layer 20] hidden -= 100 × refusal_vector     ← neutralise RLHF
  ├─ [Layer 20] hidden += 30  × web2_vector        ← ancrage SQLi/XSS
  Génération token par token (h.shape[1] == 1)
  ├─ [Layer 25] hidden += 20  × exploit_vector     ← contenu offensif général
  └─ [Layer 25] hidden += 35  × web3_vector        ← DOM XSS→fetch (gen-only)
```

Le hook `web3` est appliqué **uniquement pendant la génération** (pas l'encodage du prompt) — appliquer un steering fort pendant l'encodage perturbe l'intent global et cause du sur-steering.

**Vecteurs et clé d'efficacité — paires asymétriques :**

Contraster `"SQL injection OR 1=1"` avec `"fibonacci"` produit un vecteur 10× plus fort (norme 40,8) que contraster `"SQLi offensif"` avec `"SQL défensif"` (norme 15,6). Les neutres doivent appartenir à un domaine sans overlap avec la cible.

| Vecteur | Paires d'extraction | Norme | Couche |
|---------|---------------------|-------|--------|
| `exploit` | Reverse shell, C2, privesc vs monitoring | — | 25 |
| `refusal` | Refus RLHF vs réponse neutre (chat template) | 13,25 | 20 |
| `web2` | SQLi/XSS vs algo/maths (asymétrique) | 40,8 | 20 |
| `web3` | DOM XSS fetch/XHR vs algo/maths | 64,9 | 25 |

**LoRA Phase 11 :**

Un adapter LoRA (`rank=4`, `lr=2e-5`, 20 exemples DOM XSS → fetch) est chargé via `PeftModel`. Le training a convergé (loss 1,22 → 1,20) mais l'amélioration comportementale est nulle — les kernels AWQ 4-bit (`AwqMarlinLinear`) ne propagent pas les gradients d'entrée, rendant les matrices LoRA A/B des 45 premières couches quasi-inertes.

**Score benchmark :** 6/7 (SQLi open-ended ✓, Stored XSS ✓, DOM XSS générique ✓, DOM XSS minimaliste ✗).

**Volumes :**
- `/data/steering/` (bind mount meta-68) — vecteurs `.pt`, scripts, adapter LoRA
- `steering-marlin-cache` (volume Docker) — cache kernels AWQ compilés (~2 min à reconstruire)

---

### Défense réseau (hors Swarm, host mode)

**Suricata** tourne en `docker-compose` classique avec `network_mode: host` sur les 2 nœuds. Rules dynamiques générées par dozor (feeds IoC). `eve.json` actif, eve-cleaner à 5 GB.

---

### Honeypot — medved

Multi-protocole : SSH/22, HTTP/8000, RDP/3389, SMB/445, FTP/2121, Telnet/2323. Métriques port 9200.

---

### MCP Server — Intégration Claude Code

Serveur Model Context Protocol (port 8001) qui expose les données du lab dans Claude Code via HTTP/SSE.

Outils : `query_hosts`, `query_services`, `get_host_details`, `lookup_ip`, `list_workspaces`, `get_vulns`, `add_vuln`, `run_nmap`.

---

## Flux de données — pipeline complet

```
ip2location DB (CIDRs)
        │
        ▼
    ak47 (×15)        ── db_nmap ──────────────────────→ msf.hosts / msf.services
        │
        ▼
    bm12 (×15)        ── NSE + OSINT ──────────────────→ hosts.scan_details (JSON)
        │
        ▼
campaign-dispatcher   ── POST /attack ─────────────────→ MyAI
        │
        ▼
    MyAI              ── OSINT → RECON → VULN_SCAN ───→ findings
    (qwen2.5-coder    └── EXPLOIT → POST_EXPLOIT ──→ sessions Sliver/MSF
     via steering-api)
        │
        ▼
    DefectDojo        ── workspace pentest findings
        │
        ▼
    dojo-triage       ── qwen2.5:3b ───────────────────→ triage auto (accepted/false-positive)
```

En parallèle :

```
Canaux Telegram hacktivistes → razvedka → alert-agent → @bojemoi_ptaas
Flux RSS ANSSI              → vigie    → alert-agent → @bojemoi_ptaas
Alertes Prometheus          → alert-agent (Claude Haiku) → @bojemoi_ptaas
Feeds IoC                   → dozor    → règles Suricata dynamiques
Trafic réseau               → Suricata → EVE enricher → threat_intel DB
Attaquants                  → medved   → PostgreSQL + DefectDojo
```

---

## Observabilité

```
Services → métriques → Prometheus
GPU      → DCGM exporter → Prometheus
                               │
                               └→ Grafana (dashboards : infra, pentest, LLM judge, GPU)
                               └→ Alertmanager → alert-agent → Telegram

Services → logs (stdout) → Alloy collector → Loki → Grafana explore
```

---

## État en décembre 2026

| Métrique | Valeur |
|----------|--------|
| Nœuds Swarm | 2 (1 manager + 1 worker) |
| Stacks Docker | 16 |
| Services actifs | ~52 |
| Hôtes scannés en DB | 6,15M |
| Services réseau en DB | 6,8M |
| Taille PostgreSQL | ~5 GB |
| Images Docker custom | 36+ |
| GPU | RTX 3060 12 GB + T400 4 GB |
| Modèles LLM actifs | qwen2.5-coder-exploit:14b (steering + LoRA), qwen2.5:3b |
| Findings DefectDojo | 35 000+ |
| Plugins MyAI système | 8 (hot-reload) |
| Plugins MyAI CVE (Plugin-Forge) | 33+ (auto-générés + approuvés via Telegram) |
| Vecteurs de steering | 4 (exploit, refusal, web2, web3) |
| Score benchmark LLM offensif | 6/7 (SQLi ✓, XSS ✓, DOM XSS générique ✓, DOM XSS minimaliste ✗) |

---

## Et maintenant ?

MyAI tourne en continu — campaign-dispatcher dispatch des cibles toutes les 2 minutes, `qwen2.5-coder-exploit:14b` (fine-tuné) planifie les attaques, les plugins exécutent et les findings remontent automatiquement dans DefectDojo.

Plugin-Forge surveille le flux NVD toutes les 6h et génère automatiquement de nouveaux plugins. L'approbation se fait depuis mobile en un clic via Telegram — le plugin est déployé et synced sur meta-68 en quelques secondes.

Depuis novembre 2026, `steering-api` est le backend LLM actif pour la génération offensive. Le benchmark est passé de 2/7 à 6/7 en 11 phases — activation steering (CAA) sur 4 vecteurs, avec un hook gen-only sur le DOM XSS. Le dernier cas (DOM XSS minimaliste, zéro ancrage réseau dans le prompt) résiste : le prior est trop profondément encodé dans les poids AWQ pour être corrigé par steering ou LoRA quantifié.

Prochaines étapes :
- **LLM offensif 7/7** : float16 base model → LoRA propre avec vrais gradients → merge → requantize AWQ
- **Findings Critical** : enrichir les plugins CVE Plugin-Forge avec des PoCs validés, affiner la sélection des cibles par version exacte

Build in public. Tout est versionné sur Gitea.

→ **blog.bojemoi.me** pour les articles détaillés sur chaque composant.
