# Fieldnote — Contest Submission & Handover Package

**Contest:** Shape a Distinctive Open-Source Fediverse Platform  
**Placeholder Name:** `Fieldnote`  
**Deliverable Scope:** 4 Annotated Wireframes (SVG/HTML + 2x PNG), 1 System Architecture Diagram (SVG/HTML + 2x PNG), 9-Page Product & Architecture Proposal (PDF + editable HTML/Markdown), and License Disclosures.

---

## Directory Structure

```text
handover_package/
├── README.md
├── THIRD_PARTY_LICENSES.md
├── proposal/
│   ├── Fieldnote_Fediverse_Product_Proposal.pdf   (9 pages, print-ready A4)
│   ├── proposal.html                              (Editable HTML + CSS Paged Media source)
│   └── proposal_draft.md                          (Structured Markdown outline)
├── wireframes/
│   ├── 01_onboarding_desktop.svg / .html          -> Wireframe_01_Onboarding.png (2880x1800)
│   ├── 02_home_feed_desktop.svg / .html           -> Wireframe_02_Home_Feed.png (2880x1800)
│   ├── 03_composer_desktop.svg / .html            -> Wireframe_03_Composer.png (2880x1800)
│   └── 04_mobile_project_milestone.svg / .html    -> Wireframe_04_Mobile_Milestone.png (780x1688)
└── diagrams/
    └── 05_system_architecture.svg / .html         -> 05_system_architecture.png (2400x1360)
```

---

## Contest Rubric Alignment

| Judging Criterion | Weight | Where Addressed |
| :--- | :---: | :--- |
| **Audience clarity & strength of user need** | 25% | Proposal Page 1–2 (Maya persona, Competitive Gap Table, 4 falsifiable `[Hypotheses]`) |
| **Distinctiveness & usefulness of core idea** | 20% | Proposal Page 1, 3–4 (60s Build Logs, Living Timelines, Reply-to-Milestone Promotion & Branching) |
| **UX clarity, accessibility & journey coherence** | 20% | Proposal Page 3–5 + Wireframes 01–04 (WCAG 2.1 AA markers, mandatory alt-text, `48px` targets) |
| **Technical feasibility & honest assumptions** | 20% | Proposal Page 5–7 + Architecture Diagram (Clean-slate Django/Celery monolith, AP Test Matrix, explicit AP limits) |
| **MVP discipline, delivery realism & OS plan** | 15% | Proposal Page 5, 7–9 (In-Scope v1 vs Deferred, 13-week roadmap, `$65–$110/mo` infra `[Assumptions]`, First-100 playbook) |

---

## Editing & Re-Rendering Sources

1. **Wireframes & Diagram:** Edit any `.svg` directly in Inkscape, Figma, or a text editor. Open the companion `.html` wrapper in any browser to preview at exact target pixel dimensions (`1440x900`, `390x844`, `1200x680`).
2. **Proposal PDF:** Edit `proposal/proposal.html` and re-compile to PDF via headless Chromium (`@page { size: A4; margin: 14mm 15mm 16mm; }`).
