# Method and sources

This page explains how the MedTech AI Act Navigator reaches its result, and which legal texts and guidance each step is based on, so the logic can be checked rather than taken on trust.

**Legal status checked:** 4 December 2026, against the consolidated AI Act as amended by Regulation (EU) 2026/1744 (Digital Omnibus on AI, in force since 27 July 2026).

The tool supports a regulatory assessment. It does not replace one, and it is not legal advice.

## 1. Is it an AI system?

| Step | Rule applied | Source |
| --- | --- | --- |
| Software that infers from inputs how to generate outputs (predictions, classifications, recommendations) counts as an AI system. Fixed rules written entirely by people usually do not. "Unsure" is treated as "yes". | Definition of "AI system" | AI Act, Article 3(1); Commission guidelines on the definition of an AI system (February 2025) |

## 2. High-risk through Article 6(1)

AI in a medical device is high-risk under Article 6(1) only if **both** conditions hold:

1. The AI system is itself a medical device or IVD, or is a safety component of one.
2. The device needs a third-party conformity assessment by a notified body under the MDR or IVDR.

| Answer in the tool | Notified body involved? | Result | Source |
| --- | --- | --- | --- |
| MDR class IIa, IIb, III | Yes | High-risk | MDR Article 52; Annex VIII |
| MDR class I sterile, with measuring function or reusable surgical (Is / Im / Ir) | Yes, for those aspects | High-risk | MDR Article 52(7) |
| MDR class I (self-certified) | No | Not high-risk via Article 6(1) | MDR Article 52(7) |
| In-house device (MDR Article 5(5)) | No | Not high-risk via Article 6(1) | MDR Article 5(5) |
| IVDR class B, C, D, sterile class A | Yes | High-risk | IVDR Article 48; Annex VIII |
| IVDR class A (non-sterile) | No | Not high-risk via Article 6(1) | IVDR Article 48(10) |
| AI is a product feature with no safety function | – | Not high-risk via Article 6(1) | AI Act Article 6(1); MDCG 2025-6 / AIB 2025-1 |
| No medical purpose (administration, coding, staffing) | – | Outside Article 6(1); check Annex III separately | AI Act Article 6(2), Annex III |
| Not high-risk via Article 6(1), but used for emergency triage or for eligibility for public healthcare | – | High-risk via Annex III, point 5 | AI Act Article 6(2), Annex III point 5 |

Annex I lists the MDR and IVDR in Section A, which is what links them to Article 6(1).

Being high-risk under the AI Act does **not** change the MDR or IVDR class of the device.

## 3. MDR Rule 11 helper

For software that is itself a device and not yet classified, three questions apply MDR Annex VIII, Rule 11:

- Information used for diagnostic or therapeutic decisions: class IIa by default; class IIb if a wrong decision could cause a serious deterioration of health or a surgical intervention; class III if it could cause death or an irreversible deterioration.
- Software that monitors physiological processes: class IIa; class IIb if it monitors vital parameters where variations could result in immediate danger.
- All other software: class I.

Source: MDR Annex VIII, Rule 11; MDCG 2019-11 (qualification and classification of software).

## 4. Dates shown

| Obligation | Applies from | Source |
| --- | --- | --- |
| Prohibited practices (Article 5), AI literacy (Article 4) | 2 February 2025 | AI Act Article 113 |
| Transparency duties (Article 50) | 2 August 2026 (Article 50(2) grace period to 2 December 2026 for systems already on the market) | AI Act Article 113 as amended by 2026/1744 |
| High-risk obligations for stand-alone uses in Annex III | 2 December 2027 | AI Act Article 113 as amended by 2026/1744 |
| High-risk obligations for AI under Annex I, including medical devices and IVDs | 2 August 2028 (previously 2 August 2027) | AI Act Article 113 as amended by 2026/1744 |

## 5. Obligation checklist and MDR mapping

For a high-risk result, each AI Act requirement is mapped to the place in an existing MDR/IVDR quality system where it is usually covered. The mapping is a practical starting point; the notified body decides what is sufficient.

| AI Act | Requirement | Usually covered in |
| --- | --- | --- |
| Article 9 | Risk management system | ISO 14971 risk file; MDR Annex I §3 |
| Article 10 | Data and data governance | Clinical evaluation (MDR Annex XIV); performance evaluation for IVDs |
| Article 11, Annex IV | Technical documentation | MDR Annex II and III technical file |
| Article 12 | Record-keeping (logging) | IEC 62304 software requirements; MDR Annex I §17 |
| Article 13 | Transparency and instructions for use | IFU, MDR Annex I §23.4 |
| Article 14 | Human oversight | Usability engineering file (IEC 62366-1) |
| Article 15 | Accuracy, robustness, cybersecurity | MDR Annex I §17.2 and §17.4; MDCG 2019-16 |
| Article 17 | Quality management system | ISO 13485 QMS; MDR Article 10(9) |
| Article 43 | Conformity assessment | Existing notified-body route |
| Article 43(4) | Pre-determined changes | Significant-change assessment (MDCG 2020-3) |
| Articles 47–48 | Declaration of conformity and CE marking | MDR Annex IV declaration |
| Article 72 | Post-market monitoring | MDR Articles 83–86, PMS plan and PSUR |
| Article 73 | Serious incident reporting | MDR Article 87 vigilance |

Deployer duties (Articles 4, 26 and 27) and transparency duties (Article 50) are shown separately, depending on who uses the system.

## 6. Limitations

- Qualification as a medical device, safety-component status and Article 6(3) derogations are judgement calls. The tool flags them but cannot decide them.
- Of the Annex III uses, only point 5 (emergency triage, eligibility for public healthcare) is checked. Other Annex III areas are out of scope.
- National rules, the GDPR and the European Health Data Space are out of scope.
- Harmonised standards under the AI Act are still being written; the mapping will change when they are published.

## Sources

- [Regulation (EU) 2024/1689 (AI Act)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
- [Regulation (EU) 2026/1744 (Digital Omnibus on AI)](https://eur-lex.europa.eu/eli/reg/2026/1744/oj)
- [Regulation (EU) 2017/745 (MDR)](https://eur-lex.europa.eu/eli/reg/2017/745/oj)
- [Regulation (EU) 2017/746 (IVDR)](https://eur-lex.europa.eu/eli/reg/2017/746/oj)
- [MDCG 2025-6 / AIB 2025-1, interplay between MDR/IVDR and the AI Act; MDCG 2019-11; MDCG 2019-16; MDCG 2020-3](https://health.ec.europa.eu/medical-devices-sector/new-regulations/guidance-mdcg-endorsed-documents-and-other-guidance_en)

Found an error or a change in the law? Please [open an issue](https://github.com/harishindl/medtech-ai-act-navigator/issues).
