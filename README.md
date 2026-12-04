# MedTech AI Act Navigator

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24845651.svg)](https://doi.org/10.5281/zenodo.24845651) [![Release](https://img.shields.io/github/v/release/harishindl/medtech-ai-act-navigator)](https://github.com/harishindl/medtech-ai-act-navigator/releases) [![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

**Live tool: https://harishindl.github.io/medtech-ai-act-navigator/** · **Deutsch: https://harishindl.github.io/medtech-ai-act-navigator/de/**

AI in a medical device now sits under two regulations at once: the MDR or IVDR, and the EU AI Act. This page answers the questions most teams start with:

- Is our AI system high-risk under the AI Act?
- From which date do the obligations apply?
- Which obligations are new, and where do they fit into the technical file, risk file, PMS plan and QMS we already have?

Pick one of eight example products (chest X-ray triage, ECG patch, sepsis warning, insulin dosing, symptom-checker chatbot, IVD cell classification, emergency triage, staff scheduling) or answer up to ten questions and you get a classification with the reasoning behind it, a timeline, and a checklist that maps each AI Act article to its MDR/IVDR counterpart. Answers are stored in the page URL, so you can share an assessment by copying the link. The checklist can be copied as Markdown or printed to PDF.

## What it covers

- Article 6(1) classification via Annex I, following MDCG 2025-6 / AIB 2025-1: AI that is a device or a safety component and needs a notified body is high-risk. The MDR/IVDR class itself does not change.
- A helper for MDR Annex VIII Rule 11 if the software has not been classified yet.
- Annex III point 5 (emergency triage, eligibility for public healthcare) for AI outside the device route.
- Transparency duties under Article 50 and change control for systems that keep learning (Article 43(4)).
- Dates as amended by the Digital Omnibus on AI, Regulation (EU) 2026/1744: high-risk obligations for AI in medical devices apply from **2 August 2028**, for Annex III uses from **2 December 2027**.

## Privacy

Everything runs in the browser. No analytics, no external fonts, no server calls. Checklist progress is kept in local storage on your device.

## Limits

This is a structured reading of the law and guidance as of December 2026, not legal advice. Borderline questions (qualification as a medical device, whether something is a safety component, Article 6(3) derogations) need a regulatory specialist and, where relevant, your notified body. Corrections and suggestions are welcome as issues.

## Sources

- [Regulation (EU) 2024/1689 (AI Act)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
- [Regulation (EU) 2026/1744 (Digital Omnibus on AI)](https://eur-lex.europa.eu/eli/reg/2026/1744/oj)
- MDCG 2025-6 / AIB 2025-1, Interplay between the MDR/IVDR and the AI Act (June 2025)
- [Regulation (EU) 2017/745 (MDR)](https://eur-lex.europa.eu/eli/reg/2017/745/oj), Annex VIII

## Method, sources and citation

- **[METHOD.md](METHOD.md)** lists every rule the tool applies and the article or guidance it comes from, with the date the legal status was last checked.
- **[CHANGELOG.md](CHANGELOG.md)** records what changed in each release.
- To cite this tool, use the DOI [10.5281/zenodo.24845651](https://doi.org/10.5281/zenodo.24845651) (always points to the latest version) or the **"Cite this repository"** button on GitHub.

## Author

Harish Thotli, project manager in regulated MedTech development. [LinkedIn](https://www.linkedin.com/in/harishthotli)

MIT licence.
