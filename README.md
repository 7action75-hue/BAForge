# BAForge v3.1

**Forged in 25 years of delivery** — AI-Powered BA Toolkit for Regulated Transformation Projects.

## Live demo

Pre-loaded with a Banking Event-Based Accounting project (AXWAY + INFOR CloudSuite).

## Quick deploy to GitHub Pages

1. Create a new repository (e.g. `baforge`)
2. Upload the entire contents of this folder to the root
3. Go to **Settings → Pages → Source: main branch → Save**
4. Live at `https://username.github.io/baforge/`

No build step. No npm. No webpack. Everything runs client-side.

## Repository structure

```
baforge/
├── index.html                     ← Hub page linking all apps & downloads
├── apps/
│   ├── baforge-agent.html         ← 14-phase transformation wizard
│   ├── baforge-methodology.html   ← 31-task methodology map
│   ├── baforge-gallery.html       ← Cross-reference template explorer
│   ├── yaml-config.html           ← YAML config generator
│   ├── schema-validator.html      ← YAML schema validator (A-F scoring)
│   ├── yaml-to-word.html          ← YAML to Word converter
│   └── landing.html               ← Product marketing page
├── templates/
│   ├── BAForge_Template_IMMOGEST.xlsx          (19 sheets)
│   ├── BAForge_Template_Banking_PSD3.xlsx      (17 sheets)
│   ├── BAForge_Template_Insurance_IFRS17.xlsx  (16 sheets)
│   └── BAForge_Workshop_Templates.xlsx         (27 sheets)
├── docs/
│   ├── BAForge_Documentation.md
│   └── BAForge_PitchDeck.pptx
├── assets/
│   ├── baforge-logo.svg
│   └── sample-config.yaml
├── csv-datasets/
│   ├── immogest_csv_dataset.tar.gz
│   ├── templates_banking_psd3.tar.gz
│   └── templates_insurance_ifrs17.tar.gz
└── jsx-source/                    ← Original JSX for Claude.ai artifacts
    └── (7 .jsx files)
```

## What's inside

- **7 interactive apps** — all run in-browser, zero backend
- **4 Excel workbooks** — 79 sheets total across 3 domains + workshop templates
- **14 agent phases** across 6 groups: Plan, Define, Execute, Validate, Deliver, Govern
- **31 methodology tasks** with 120+ cross-references
- **Governance suite**: RACI, Risk Register, Change Requests, Assumptions, Decisions, NFRs, Data Volumes
- **AI document generation**: BRD, Functional Specs, Gap Analysis, Business Case, Field Mapping, API Specs
- **Compliance engine**: 8 industry domains
- **Sequence diagram auto-generation** from API specs

## Tech stack

React 18 (CDN) + Babel standalone (in-browser JSX) + Claude API (AI features)

## Author

**SFL Consulting — Stéphane François Lefort**
Senior BA & BI Expert | 25+ years | Lean Six Sigma Black Belt | SAP BO 11yr

*BAForge — where specifications are forged.*
