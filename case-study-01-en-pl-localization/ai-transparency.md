# AI Transparency & Human-in-the-Loop Governance

**Project:** EN–PL Software & AI Interface Localization (`Personal Demonstration Project — Human-in-the-Loop`)

---

## 1. Purpose of This Disclosure

To maintain complete professional honesty for prospective clients and technical reviewers, this document explicitly separates human authorship from AI-assisted instruction and auditing. No AI-generated translations are presented as human work, and no commercial client relationships are implied.

---

## 2. Role Separation Matrix

| Workflow Activity | Executed By | Role & Verification Details |
| :--- | :---: | :--- |
| **Synthetic Source Scenarios (`TaskFlow AI`, `VoiceScribe QA`)** | **AI (Gemini)** | Generated the two fictional English UI string sets (`11` strings in Set A, `10` strings in Set B) with component tags for examination purposes. |
| **Initial Baseline Translations (`Set A`, `11` strings)** | **Human (Michał Jakub Padula)** | Translated and localized 100% manually without machine translation (DeepL/Google Translate) or AI text generators. |
| **Baseline Defect Audit & Grading (`2.0/4`)** | **AI (Gemini)** | Audited every baseline string, identified technical and linguistic errors (`{ilość}`, typos, glossary drift), and assigned the initial `2.0/4` rubric score. |
| **Remediation Guidance & Mobile Worksheet** | **AI (Gemini)** | Formatted a mobile-friendly revision template and provided 5 tiered diagnostic rules without supplying ready-made Polish translations. |
| **Set A Workshop Revisions** | **Human (Michał Jakub Padula)** | Executed all text revisions, restored `{count}`, unified the 5-term glossary, and redesigned the numeric counter manually. |
| **Independent Retest Translations (`Set B`, `10` strings)** | **Human (Michał Jakub Padula)** | Localized all 10 new strings and created the 4-term glossary manually without AI assistance, consulting bilingual dictionaries (`PWN`/`Diki`) for term disambiguation. |
| **Self-QA Proofreading Pass** | **Human (Michał Jakub Padula)** | Performed manual reverse-order proofreading and documented self-QA checks prior to submission. |
| **Retest Evaluation (`3.0/4`) & Client Simulation** | **AI (Gemini)** | Graded Set B against the rubric (`3.0/4 — PASSED`), logged remaining linguistic issues (`B-02`, `B-04`, `B-05`), and conducted a 4-question simulated client interview. |
| **Final Documentation & Audit Verification** | **Human + AI (Collaborative)** | Structured and formatted into repository files by AI based strictly on verified session logs, subject to final human review (`DRAFT — READY FOR USER REVIEW`). |

---

## 3. What AI Did Not Do

* AI **did not** translate or rewrite the user's baseline or retest strings.
* AI **did not** fabricate commercial clients, live software screenshots, character-limit benchmarks, or production deployment metrics.
* AI **did not** conceal errors made during the baseline test (`2.0/4`) or residual defects found during the passed retest (`3.0/4`).
