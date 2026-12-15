<div align="center">

<img src="assets/logo.png" width="180" alt="OMNI-INTEL">

# O M N I - I N T E L

### Intelligence Without Boundaries

Democratizing intelligence through accessible artificial intelligence.

![Status](https://img.shields.io/badge/Status-Working_Prototype-16a34a?style=for-the-badge)
![Research](https://img.shields.io/badge/Project-Academic_Research-2563eb?style=for-the-badge)
![AI](https://img.shields.io/badge/AI-Local_Inference-9333ea?style=for-the-badge)
![Architecture](https://img.shields.io/badge/Architecture-Distributed-475569?style=for-the-badge)

</div>

---

## About OMNI-INTEL

OMNI-INTEL is a multidisciplinary intelligence platform
developed as an undergraduate senior project.

It brings together publicly available information,
local artificial intelligence and distributed computing
to support accessible, evidence-driven intelligence analysis.

Our vision is to make advanced intelligence capabilities
more accessible without requiring expensive computing infrastructure.

## Research

### Democratizing Intelligence: Bridging Information Inequality Through Accessible Artificial Intelligence

**Primary Research Question**

> To what extent can affordable and accessible artificial intelligence reduce information inequality between resource-limited individuals and well-resourced institutions?

**Secondary Research Question**

> How can AI-powered multi-domain intelligence platforms empower non-experts to make informed decisions in complex information environments?

OMNI-INTEL serves as the practical implementation
of this research.

The project investigates accessibility, affordability,
information quality, computational efficiency and reliability.

The research hypothesis remains subject to empirical evaluation.

## Intelligence Domains

| Domain | Focus |
|---|---|
| Cybersecurity | Threat intelligence and defensive analysis |
| Geopolitics | International affairs and strategic developments |
| Business | Economic and organizational intelligence |
| Media | Information coverage and contextual analysis |

## Conceptual Architecture

**Three computers. Four language models. One embedding model. One intelligence platform.**

```mermaid
flowchart TD
    A[Public Intelligence Sources] --> B[Collection and Enrichment]
    B --> C[(Intelligence Database)]

    subgraph N1["NODE-01 · Local Intelligence Engine"]
        D[Local Analysis]
        Q1["Qwen2.5 1.5B - Primary"]
        G1["Gemma 4 E2B - Secondary"]
        EM["Nomic Embed Text - Installed"]
        O[CTI Scheduler and Orchestrator]

        D --> Q1
        D --> G1
    end

    C --> D
    Q1 --> C
    G1 --> C

    C --> O
    C --> CR[Cross-Domain Correlation]

    O --> E[Prepared Evidence and Jobs]

    subgraph N2["NODE-02 · CPU Worker"]
        G2[Gemma 4 E4B]
    end

    subgraph N3["NODE-03 · GPU Worker"]
        Q3[Qwen3 4B Instruct]
    end

    E --> G2
    E --> Q3

    G2 --> V[Evidence Validation]
    Q3 --> V
    V --> CP[Dual-Model Comparison]
    CP --> HR[Human Review and Command Center]
    CR --> HR
    C --> HR

    classDef qwen fill:#193655,stroke:#6396d8,color:#e5efff
    classDef gemma fill:#35294f,stroke:#a18bd2,color:#eee5ff
    classDef embed fill:#293e39,stroke:#6fae92,color:#e0fff0
    classDef validation fill:#203c32,stroke:#6fae92,color:#e0fff0

    class Q1,Q3 qwen
    class G1,G2 gemma
    class EM embed
    class V,CP validation
```

### AI Model Inventory

| Node | Model | Responsibility |
|---|---|---|
| NODE-01 | Qwen2.5 1.5B | Configured primary local analysis model |
| NODE-01 | Gemma 4 E2B | Configured secondary local analysis model |
| NODE-01 | Nomic Embed Text | Installed embedding model for semantic representation |
| NODE-02 | Gemma 4 E4B | Distributed CTI investigation |
| NODE-03 | Qwen3 4B Instruct | Distributed CTI investigation |

The infrastructure contains four generative language models
and one embedding model across three physical computers.

The NODE-01 generative models are installed and referenced
in the development backend. Nomic Embed Text is installed;
its active runtime integration remains to be verified.

The two distributed CTI models have successfully completed
automated investigations.

Model selection and scheduling allow the project to explore
the allocation of AI workloads across resource-constrained
computing infrastructure.

## Technical Highlights

- Distributed AI inference using repurposed computers.
- Four locally hosted Gemma and Qwen language models.
- Nomic Embed Text embedding model installed on the central node.
- Lightweight local analysis and specialized distributed investigations.
- Automated intelligence collection and prioritization.
- Evidence-driven cybersecurity investigations.
- Structured AI output validation.
- Bounded automatic correction of invalid model responses.
- Dual-model intelligence comparison.
- Interactive intelligence command center.
- Automated historical intelligence enrichment.

## Technology

| Layer | Technology |
|---|---|
| Backend | Python and FastAPI |
| Artificial Intelligence | Ollama, Qwen2.5 1.5B, Gemma 4 E2B, Gemma 4 E4B, Qwen3 4B Instruct |
| Embeddings | Nomic Embed Text (installed; runtime use pending verification) |
| Data Management | SQLite |
| Frontend | HTML, CSS and JavaScript |
| Infrastructure | Linux and Windows |
| Version Control | Git and GitHub |

## Development Milestones

- Initial working intelligence platform.
- Multi-domain intelligence integration.
- Distributed local AI infrastructure.
- Successful investigations using two independent models.
- Automated historical vulnerability investigations.
- Automatic structured-output recovery.
- Verified unattended processing on both AI workers.

## Research Roadmap

- Evaluate intelligence quality and evidence accuracy.
- Benchmark computational efficiency and operating costs.
- Improve cross-domain correlation.
- Evaluate accessibility for non-expert users.
- Measure information-access improvements.
- Prepare academic findings and demonstrations.

## Responsible Intelligence

OMNI-INTEL is designed for lawful, defensive
and research-oriented intelligence analysis.

AI-generated findings require appropriate verification.
Model agreement does not constitute independent proof.

This repository is a public project showcase.
The implementation repository, operational configurations
and intelligence databases remain private.

## Development Team

- [Nizar Haddad](https://github.com/Nizar1Haddad)
- [Charbel Tannous](https://github.com/Chablex012)
- [Mohamad Chakaroun](https://github.com/MCHAKZ)

American University of Science and Technology

Information and Communications Technology

Senior Project

---

<div align="center">

**OMNI-INTEL**

*Intelligence Without Boundaries*

Copyright 2026 OMNI-INTEL Development Team.

</div>
