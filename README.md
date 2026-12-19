<div align="center">

<img src="assets/logo.png" width="180" alt="OMNI-INTEL emblem">

# O M N I - I N T E L

### Intelligence Without Boundaries

**Making AI-assisted intelligence analysis more accessible through affordable computing.**

![Version](https://img.shields.io/badge/Version-v0.4.0-2563eb?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Research_Prototype-16a34a?style=for-the-badge)
![AI](https://img.shields.io/badge/AI-Local_Inference-9333ea?style=for-the-badge)
![Architecture](https://img.shields.io/badge/Architecture-Distributed-2563eb?style=for-the-badge)
![Research](https://img.shields.io/badge/Research-Technical_Evaluation_Next-475569?style=for-the-badge)

[Overview](#overview) · [Research](#research) · [Capabilities](#core-capabilities) · [Roadmap](#development-roadmap) · [Team](#development-team)

</div>

---

## Overview

OMNI-INTEL is a university research prototype that brings cybersecurity, geopolitics,
business and media intelligence into a unified analytical environment.

The platform collects and organizes publicly available information, supports
AI-assisted investigation, preserves evidence and presents potential relationships
through an interactive command center. Local inference and distributed computing
allow it to explore analytical workflows on accessible hardware rather than
assuming enterprise-scale infrastructure.

Its objective is to support human judgment, not replace it.

## Research

**Democratizing Intelligence: Bridging Information Inequality Through Accessible AI**

Access to intelligence depends on more than information availability. It also
depends on the time, resources and expertise required to interpret that information.
OMNI-INTEL examines whether affordable, locally hosted AI can reduce these barriers.

The research considers two broad questions:

- To what extent can accessible AI reduce analytical barriers between resource-limited
  individuals and better-resourced institutions?
- How can AI-assisted multi-domain intelligence help non-experts interpret
  complex information while preserving appropriate uncertainty and human judgment?

Cyber threat intelligence is the primary technical evaluation domain, supported
by selected cross-domain scenarios. Future evaluation will compare evidence
quality, accuracy, analytical efficiency, resource requirements and accessibility
against appropriate alternatives. Research methods and participant activities
remain subject to academic review and applicable approvals.

## Intelligence domains

| Domain | Analytical focus |
| --- | --- |
| Cybersecurity | Vulnerabilities, threat activity, technical indicators and defensive context |
| Geopolitics | Regional developments, policy, alliances and international events |
| Business | Organizations, markets, supply chains and operational disruption |
| Media | News coverage, source context and connections between reports |

## Core capabilities

| Capability | Purpose |
| --- | --- |
| Intelligence aggregation | Organize publicly available information across domains |
| AI-assisted investigation | Extract structured findings from supplied evidence |
| Distributed analysis | Coordinate independent passes by local AI models |
| Evidence and provenance | Preserve quotations and source references; retain unknown findings |
| Model comparison | Surface agreements, candidate findings and disagreements for review |
| Historical intelligence | Preserve versioned dossiers and revisit cases when evidence changes |
| Link Analysis | Explore evidence-supported relationships, connected reports and timelines |
| Command center | Present intelligence, investigation status and analytical context in one interface |

For cybersecurity investigations, the analytical framework considers **WHO**, **HOW**,
**WHAT** and **WHY**, with separate **PROTECT** guidance for defensive review.
Recommendations require applicability checks and human verification.

## System architecture

[View the architecture illustration](docs/architecture.svg).

The platform uses a three-node architecture. A controller coordinates collection,
scheduling, validation, archival and presentation. Two analytical workers perform
separate evidence-based investigations using locally hosted models. A comparison
layer preserves candidate findings and disagreement rather than treating model
agreement as proof of truth.

```mermaid
flowchart TD
    S["Publicly available sources"] --> C["Collection and preparation"]
    C --> O["Central intelligence controller"]
    O --> A["Local analysis worker A"]
    O --> B["Local analysis worker B"]
    A --> V["Evidence validation and comparison"]
    B --> V
    V --> H["Versioned intelligence archive"]
    H --> D["Command center and Link Analysis"]
    V --> R["Analyst review"]
```

The diagram describes the conceptual workflow, not the private deployment topology.

## Latest milestone — v0.4.0

**Stabilization & Research Readiness · 19 December 2026**

This milestone strengthens the existing prototype and establishes a foundation
for controlled technical evaluation.

- **Distributed processing:** automatic investigation scheduling, bounded retries,
  interruption recovery and worker-state monitoring.
- **Intelligence quality:** structured outputs, evidence validation, conservative
  semantic review and preservation of valid findings during corrections.
- **Historical intelligence:** persistent, versioned dossiers and integrity checks.
- **Correlation:** evidence-gated Link Analysis, with contextual treatment of time
  and geography and clearer distinction between related reports and shared incidents.
- **Reliability and deployment:** targeted regression checks, database backups,
  dashboard and API verification, and documented recovery procedures.

The release-candidate audit recorded **33 passed engineering checks, zero failures
and zero warnings**, with deferred validation items documented separately.
These checks establish the milestone's operational readiness within its tested
scope; they are not formal research results or a production reliability guarantee.

## Development roadmap

| Milestone | Focus | Status |
| --- | --- | --- |
| v0.3.0 | Architecture and intelligence exploration | Versioned |
| v0.4.0 | Stabilization and research readiness | Released |
| v0.5.0 | Technical evaluation and intelligence quality | Next |
| v0.6.0 | Human evaluation and accessibility | Planned |
| v1.0.0 | Research completion and documented findings | Planned |



## Technology

**Python · SQLite · Local AI inference · Web technologies · Linux and Windows**

The implementation emphasizes lightweight components, structured data, local
computing and reproducible development. Exact runtime configurations, deployment
details and implementation artifacts are maintained privately.

## Responsible intelligence

- Findings should remain traceable to their evidence.
- Exact quotation validation is not the same as factual or semantic verification.
- Agreement between models is not independent corroboration.
- Quantified relationship strength is heuristic, not a probability of causation.
- Uncertainty, incomplete evidence and conflicting findings should remain visible.
- Defensive guidance requires human review; the prototype does not automate remediation.

OMNI-INTEL is an academic research prototype, not a certified intelligence service,
a live public dashboard or a substitute for professional judgment.

## Repository scope

This public repository is the **project showcase**. It contains curated project
documentation and approved visual assets. The implementation, runtime state,
credentials and internal research materials are maintained separately and are
not distributed through this repository.

## Development team

| Developer | Programme |
| --- | --- |
| [Nizar Haddad](https://github.com/Nizar1Haddad) | Information and Communications Technology |
| [Charbel Tannous](https://github.com/Chablex012) | Information and Communications Technology |
| [Mohamad Chakaroun](https://github.com/MCHAKZ) | Information and Communications Technology |

**American University of Science and Technology (AUST)**

Senior Project · Information and Communications Technology

---

<div align="center">

**OMNI-INTEL**

*Intelligence Without Boundaries.*

</div>
