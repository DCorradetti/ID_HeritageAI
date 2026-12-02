# HeritageAI

### Human-Centred Multimodal AI for Built Cultural Heritage Conservation

![Status: research proposal](https://img.shields.io/badge/Status-Research_proposal-6366f1)
![Viewer: working prototype](https://img.shields.io/badge/Viewer-Working_prototype-2563eb)
![Human validation: required](https://img.shields.io/badge/Human_validation-Required-16a34a)
![Approach: evidence first](https://img.shields.io/badge/Approach-Evidence_first-0d9488)
[![Demo videos: 14](https://img.shields.io/badge/Demo_videos-14-dc2626?logo=youtube&logoColor=white)](#demo-videos)

![3D Gaussian Splatting](https://img.shields.io/badge/3D-Gaussian_Splatting-7c3aed)
![Laser point clouds](https://img.shields.io/badge/Geometry-Laser_point_clouds-0284c7)
![Knowledge graphs](https://img.shields.io/badge/Knowledge-Graphs-ea580c)
![Multimodal AI](https://img.shields.io/badge/AI-Multimodal-db2777)
![Research: multi-agent systems](https://img.shields.io/badge/Research-Multi--agent_systems-9333ea)
![Heritage units](https://img.shields.io/badge/Data_model-Heritage_units-0891b2)

**A continuous memory of the monument, from 3D survey to evidence-based conservation.**

HeritageAI is a research and development project proposed by **STAP** to connect a monument’s 3D survey with its technical knowledge, historical sources and intervention records. It aims to help specialists interpret evidence and prepare documentation while keeping diagnosis, decisions, approval and professional responsibility with qualified people.

This repository presents the project and hosts **14 demonstration videos of the HeritageAI Viewer**, the working prototype that provides the starting point for the research. It currently contains documentation and videos; the Viewer’s source code and an installation package are not included.

[Explore the videos](#demo-videos) · [See the prototype’s scope](#the-existing-heritageai-viewer) · [Read the research objectives](#research-objectives)

## From a survey to a living record

The shared building block is the **Heritage Unit**: a column, vault, altarpiece, roof or another identifiable element. Each unit has an identity and a dossier linking geometry, images, materials, anomalies, observations, tests, documents and interventions over time.

The proposed platform brings together four components:

| Component | Purpose |
| --- | --- |
| **Integrated 3D record** | Combine laser point clouds for geometry with 3D Gaussian Splatting for surface appearance; organise the record into units and families through assisted segmentation and human review. |
| **Knowledge graph** | Connect units to evidence, materials, observations, diagnoses, historical sources and interventions. |
| **Formal model of documentary requirements** | Support checks of report completeness and consistency against the requirements addressed by the project under Portuguese Decreto-Lei n.º 140/2009, keeping documentary checks distinct from expert judgement. |
| **Multimodal AI agents** | Assist inspection, diagnosis, source consultation, drafting and verification, with traceable claims and mandatory human validation. |

The intended workflow is:

**Event → Preliminary Report → Intervention monitoring → Final Report → Updated unit dossiers**

Evidence collected during one intervention becomes the starting point for the next, preserving the monument’s memory across teams and campaigns.

## The existing HeritageAI Viewer

![Prototype: existing](https://img.shields.io/badge/Prototype-Existing-2563eb)
![Case study: Guadalupe](https://img.shields.io/badge/Case_study-Ermida_de_Guadalupe-0f766e)
![Location: Algarve, Portugal](https://img.shields.io/badge/Location-Algarve%2C_Portugal-047857)
![Segmentation: human reviewed](https://img.shields.io/badge/Segmentation-Human_reviewed-65a30d)

The Viewer was developed with STAP’s own resources and has already been applied to a survey of the **Ermida de Nossa Senhora de Guadalupe**, in Vila do Bispo, Algarve. The technical annex describes a November 2026 survey authorised by Património Cultural, I.P., a Gaussian Splatting model with approximately three million primitives, and a structure of 34 units in 15 families.

The prototype already supports:

- navigation through the model and the Heritage Unit tree;
- unit dossiers containing condition records, anomalies, positioned photographs, documents, history, and HBIM and Getty AAT links;
- thematic colouring by unit, family, anomaly, data age or anchoring error;
- model segmentation with recorded human review;
- exploration of campaign comparisons and recording of anomalies, tests and measurements with campaign uncertainty.

### What the demonstrations establish

**These videos demonstrate a prototype, not a completed research platform.** In the technical annex, the demonstration’s tests and second campaign are simulated. Reliable automatic segmentation is still largely limited to floors and walls; other units require manual work. Assisted diagnosis produces drafts and has not yet undergone the verified provenance checks and independent evaluation planned for the project.

The formal model of requirements, compliance checking, legal report drafting, intervention monitoring, and metric validation across real campaigns remain research and development tasks. The videos covering these subject areas should be understood in that prototype context.

## Demo videos

[![Browse all videos](https://img.shields.io/badge/Browse-All_14_videos-dc2626?logo=youtube&logoColor=white)](videos/)
![Feature walkthroughs: 11](https://img.shields.io/badge/Feature_walkthroughs-11-2563eb)
![End-to-end walkthroughs: 3](https://img.shields.io/badge/End--to--end_walkthroughs-3-7c3aed)
![Format: MP4](https://img.shields.io/badge/Video_format-MP4-475569)

All original files are in [`videos/`](videos/). Open a link to view the video on GitHub where a preview is available, or download it. Original Portuguese filenames are preserved.

### Feature walkthroughs

| Video | Topic |
| --- | --- |
| [01 — Overview and navigation](videos/01_panoramica_navegacao.mp4) | Exploring the model and interface |
| [02 — Heritage Units](videos/02_unidades_patrimonio.mp4) | Organising the monument into units and families |
| [03 — Colouring and layers](videos/03_coloracoes_camadas.mp4) | Thematic views of the model |
| [04 — Unit dossier](videos/04_dossier.mp4) | Information associated with each unit |
| [05 — Segmentation](videos/05_segmentar.mp4) | Dividing the model and reviewing the result |
| [06 — Campaigns and comparison](videos/06_campanhas_comparacao.mp4) | The campaign comparison interface |
| [07 — Diagnosis](videos/07_diagnostico.mp4) | Demonstration of diagnosis support features |
| [08 — HDL occurrences](videos/08_ocorrencias_hdl.mp4) | Recording and managing occurrences in the Viewer |
| [09 — Documents](videos/09_documentos.mp4) | Consulting supporting documentation |
| [10 — Intervention / works](videos/10_obra.mp4) | The prototype area dedicated to interventions |
| [11 — Profiles and provenance](videos/11_perfis_proveniencia.mp4) | Profiles and provenance information |

### End-to-end walkthroughs

| Video | Workflow |
| --- | --- |
| [P1 — From scratch to segmentation](videos/P1_do_zero_segmentacao.mp4) | Getting started and organising the model |
| [P2 — Data and campaigns](videos/P2_dados_campanhas.mp4) | Exploring data and survey campaigns |
| [P3 — Diagnosis, documents and interventions](videos/P3_diagnostico_documentos_obra.mp4) | A walkthrough of the corresponding prototype areas |

## Research objectives

![Planned duration: 24 months](https://img.shields.io/badge/Planned_duration-24_months-475569)
![Planned period: 2027–2028](https://img.shields.io/badge/Planned_period-2027%E2%80%932028-475569)
![Target maturity: TRL 6](https://img.shields.io/badge/Target_maturity-TRL_6-6366f1)
![Planned validation: 2 monuments](https://img.shields.io/badge/Planned_validation-2_monuments-0d9488)

The technical annex proposes a **24-month programme, January 2027–December 2028**, leading to an integrated prototype demonstrated in a relevant environment (**TRL 6**). Validation is planned on two monuments, starting with the Ermida de Guadalupe; the second case remains to be confirmed.

| Indicator | Research target |
| --- | --- |
| Preliminary Report preparation time | **≥ 30% reduction** against a measured baseline |
| Automatically checked documentary requirements | **≥ 80%** of the identified verifiable requirements |
| Technical claims with verifiable provenance | **≥ 95%** |
| Data types associated with the record | **≥ 6** |
| Geometric deviation from an independent reference | **≤ 3 cm** |
| Agreement between assisted diagnosis and independent experts | **Cohen’s κ ≥ 0.65** |

**These are targets to be validated, not performance results already achieved by the Viewer.**

The research plan covers requirements and use cases; technical knowledge; the knowledge graph and formal requirements model; survey and segmentation; agents and traceability; platform integration; and real-world demonstrators. An exploratory decision layer will also study narrowly defined workflow questions. In the demonstrators it is planned to run in shadow mode alongside specialists, without autonomous effects on real work.

## Development principles

![Specialist oversight](https://img.shields.io/badge/Oversight-Specialist_led-16a34a)
![Evidence provenance](https://img.shields.io/badge/Research_focus-Evidence_provenance-0d9488)
![Interoperability](https://img.shields.io/badge/Design_goal-Interoperability-0284c7)
![Long-term memory](https://img.shields.io/badge/Vision-Continuous_heritage_memory-7c3aed)

- **The specialist decides.** The system proposes; the qualified professional checks, corrects, approves and signs.
- **Evidence supports each conclusion.** Claims should connect to the relevant unit, observation, source and method.
- **Performance is measured.** Components are evaluated against reference workflows and independent expert assessments.
- **Interoperability guides the design.** Planned standards include CIDOC CRM, Getty AAT and IFC, with open survey formats including PLY, LAS and E57.
- **Records persist across time.** Unit identities and dossiers connect successive campaigns and interventions.

### Planned standards and data formats

![CIDOC CRM](https://img.shields.io/badge/Planned_standard-CIDOC_CRM-0369a1)
![Getty AAT](https://img.shields.io/badge/Planned_vocabulary-Getty_AAT-0369a1)
![IFC](https://img.shields.io/badge/Planned_standard-IFC-0369a1)
![PLY](https://img.shields.io/badge/Survey_format-PLY-64748b)
![LAS](https://img.shields.io/badge/Survey_format-LAS-64748b)
![E57](https://img.shields.io/badge/Survey_format-E57-64748b)

## Source and project status

This presentation is based on the **HeritageAI Technical Annex, version 13, Italian revision DC**, available on **2 December 2026**. The annex describes a research proposal and includes details still awaiting confirmation. Dates, objectives and planned validation are therefore presented as proposed work. This page does not assert funding approval or formalised partnerships.
