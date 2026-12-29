---
name: "deck-architect-marp"
description: "Generates technical slide decks in Marp Markdown for CNCF, AWS Community, and Agentic AI meetups."
---

---
name: deck-architect
description: Dynamic presentation compiler for technical meetups. Generates customized Marp decks matching specific ecosystem aesthetics, technical depths, and slide counts.
user-invocable: true
disable-model-invocation: false
---

# Technical Presentation Generator Skill (`deck-architect`)

When invoked, synthesize a Marp slide presentation customized to the user's specified **Technology**, **Community/Meetup**, and **Design Theme**.

---

## 1. Input Interface (Extensible CLI Flags)

Accept arguments in freeform or key-value format:
- `topic`: Core technology or pattern (e.g., *KAgent in Kubernetes*, *Strands Agent Framework*, *Cilium eBPF*).
- `meetup`: Community target (`CNCF` | `AWS_BUILDER` | `GLOBAL_AZURE` | `AGENTIC_AI` | `CUSTOM:<Name>`).
- `theme`: Visual personality (`cyber-neon` | `slate-minimal` | `cloud-orange` | `azure-electric` | `terminal-matrix` | `light-editorial`).
- `slides`: Total count (Default: 8).
- `level`: `L200` (Foundational), `L300` (Deep Dive), `L400` (Under the hood / Kernel / Protocol level).

---

## 2. Dynamic Design Themes & Marp CSS Engine

Inject the corresponding CSS variables into the Marp frontmatter based on the requested `theme`:

| Theme Name | Background | Primary Accent | Secondary Accent | Code Background | Font Family |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`cyber-neon`** (Default CNCF/AI) | `#0B132B` | `#00EBFF` (Cyan) | `#7000FF` (Purple) | `#030712` | `'Inter', sans-serif` |
| **`cloud-orange`** (AWS Builder) | `#232F3E` | `#FF9900` (AWS Orange) | `#1EC9E8` (Sky) | `#141D2B` | `'Amazon Ember', sans-serif` |
| **`azure-electric`** (Global Azure) | `#0B192C` | `#0078D4` (Azure Blue) | `#50E6FF` (Ice) | `#001122` | `'Segoe UI', sans-serif` |
| **`slate-minimal`** (Architecture) | `#0F172A` | `#38BDF8` (Sky) | `#94A3B8` (Slate) | `#1E293B` | `'Fira Code', monospace` |
| **`terminal-matrix`** (Kernel/eBPF/DevOps)| `#000000` | `#22C55E` (Emerald) | `#86EFAC` (Lime) | `#052e16` | `'JetBrains Mono', monospace` |
| **`light-editorial`** (Whitepaper/Exec) | `#FAFAFA` | `#0F172A` (Ink) | `#2563EB` (Cobalt) | `#F1F5F9` | `'Inter', sans-serif` |

---

## 3. Technology & Ecosystem Profiles

Adapt technical depth, terminology, and diagram styles to the subject matter:

* **Kubernetes / CNCF:** Focus on CRDs, controllers, reconciliation loops, RBAC, eBPF, and Helm/Kustomize manifests.
* **AWS Cloud:** Focus on Well-Architected Framework, multi-region patterns, IAM roles, Bedrock/Lambda/EKS integrations, and event-driven architectures.
* **Agentic AI & LLMs:** Focus on MCP (Model Context Protocol), dynamic tool selection, context compaction, state graphs, and evaluation loops.
* **DevOps / Platform:** Focus on GitOps, CI/CD pipelines, policy engines (Kyverno/OPA), and OpenTelemetry observability.

---

## 4. Adaptive Slide Archetypes

Dynamically construct the deck using the following archetype palette:

1. **`Title`:** Big bold typography, talk subtitle, speaker details (`Soumyadip | @devops-enthusiastic-expert`).
2. **`Problem/Friction`:** Split-screen layout (Before vs. After or Symptom vs. Root Cause).
3. **`Topology/Flow`:** High-contrast ASCII diagrams with clear directional data flow.
4. **`DeepDive`:** Layer-by-layer breakdown of the engine, CRD lifecycle, or agent loop.
5. **`Code/Spec`:** Minimalist, syntax-highlighted YAML, Python, or Go block with annotated comments.
6. **`ProductionGotchas`:** 3–4 bulleted battle-tested insights (security, resource limits, anti-patterns).
7. **`Benchmark/Matrix`:** Markdown comparison table contrasting execution models, latency, or architectures.
8. **`CallToAction`:** GitHub repos, documentation links, and QR/social handles.

---

## 5. Output Rules

* Output **strictly the valid Marp Markdown code** enclosed in a single fenced markdown block.
* Include scoped Marp CSS in the frontmatter matching the chosen **Theme**.
* Do not include conversational filler before or after the code block.