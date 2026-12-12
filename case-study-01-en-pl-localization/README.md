# EN–PL Software & AI Interface Localization — Linguistic & Functional QA

**Status:** `VERIFIED — PORTFOLIO CASE STUDY`  
**Project Classification:** `Personal Demonstration Project — Human-in-the-Loop`  
**Program Evaluation Status:** `PORTFOLIO READY` (Baseline: `2.0/4` | Independent Retest: `3.0/4 — PASSED`)

---

## 1. Project Overview

This repository documents a structured, two-stage English-to-Polish (`EN–PL`) software and AI interface localization project conducted as part of the *Regulus Skill Baseline & Portfolio Training Program*. Rather than presenting only polished final outputs, this case study documents the full quality assurance lifecycle: an initial unassisted baseline assessment, a root-cause defect audit, targeted revision exercises, an independent verification retest on a separate string set, and a simulated client defense review.

## 2. Objectives

* Localize English SaaS and AI-workflow user interface (UI) strings into natural, context-appropriate Polish.
* Protect technical code placeholders (`{count}`, `{used}`, `{limit}`) from translation or syntax alteration.
* Resolve Polish grammatical inflection challenges around dynamic numeric variables without relying on complex ICU pluralization rules.
* Establish and enforce project-level terminology glossaries to prevent term drift across UI components.
* Apply a structured, reverse-order self-QA process to detect punctuation, spelling, and register defects prior to delivery.

## 3. Scope

* **Language Pair:** English (`en-US`) $\rightarrow$ Polish (`pl-PL`)
* **Total Strings Processed:** 21 unique UI strings split across two distinct synthetic datasets (`11` in Set A + `10` in Set B), plus `11` revised strings from the Set A remediation workshop (`32` total dataset rows documented in `data/localization.csv`).
* **UI Component Types Covered:** Primary and secondary CTA buttons, tooltips, input field placeholders, status badges, error banners, modal dialog titles and bodies, dynamic billing/usage counters, and empty-state headlines/subtexts.
* **Out of Scope:** Live application rendering, visual screenshot QA, automated ICU plural rule compilation, and TMS/CAT tool integration.

## 4. Dataset Description

All materials used in this project are **fictional sample products / synthetic UI scenarios** created specifically for skill evaluation and demonstration purposes (no real commercial clients or proprietary product strings were used):

* **Set A — Baseline Assessment & Workshop Revision (`11` strings):** Synthetic UI strings for *TaskFlow AI* (a fictional team task and meeting-summary SaaS tool). Used first for unassisted baseline testing (`2.0/4`) and subsequently for a guided remediation workshop.
* **Set B — Independent Verification Retest (`10` strings):** A separate, unseen set of synthetic UI strings for *VoiceScribe QA* (a fictional AI audio-transcription tool). Used to verify skill transfer under independent testing conditions (`3.0/4`).

*Note: Set A and Set B contain completely different source strings and are evaluated separately rather than presented as a direct before-and-after comparison of identical items.*

## 5. Localization Methodology

1. **Component & Context Analysis:** Each string was evaluated alongside its UI component tag (`[Button]`, `[Tooltip]`, `[Modal]`, `[Status badge]`, `[Placeholder]`) to determine appropriate register, brevity, and sentence structure.
2. **Terminology Alignment:** Key domain terms were extracted into project mini-glossaries (`docs/glossary.md`) and cross-checked against all strings within each dataset.
3. **Neutralization & Syntax Adaptation:** English passive constructions and excessive possessive pronouns (`your`) were adapted into natural Polish imperative, infinitive, or impersonal forms where appropriate for modern SaaS interfaces.
4. **Placeholder & Inflection Engineering:** Dynamic variables were locked in their exact source syntax, and numeric strings were structured using label-style phrasing to remain grammatically valid across `0`, `1`, `2–4`, and `5+` values.
5. **Reverse-Order Self-QA:** Finalized Polish strings were proofread from bottom to top without viewing the English source to catch typographical errors, missing subordinate commas, and unnatural syntactic calques.

Full workflow details are available in [`docs/methodology.md`](docs/methodology.md).

## 6. Linguistic QA Process

Each string was audited across eight linguistic and functional dimensions (detailed in [`docs/qa-checklist.md`](docs/qa-checklist.md)):
* Meaning accuracy and absence of semantic shifts or pleonasms.
* Grammatical correctness (verb conjugation, noun-adjective agreement, and negative particle attachment such as *niepoprawny*).
* Polish punctuation rules (mandatory commas before subordinating conjunctions *aby/by*; omission of commas after short introductory prepositional phrases).
* UI-specific punctuation conventions (no trailing periods on CTA buttons, status badges, or headlines; preserved periods in full modal/error sentences; preserved ellipses `...` in input placeholders).
* Register consistency across user-facing prompts and error messages.

## 7. Technical QA — Placeholders & Variables

* **Variable Integrity:** In the Set A baseline test, the placeholder `{count}` was erroneously translated into `{ilość}` (`0/1` intact), which would cause runtime rendering failure. During remediation (`1/1` intact) and the independent Set B retest (`{used}` and `{limit}` — `2/2` intact), all technical variable names, casing, and curly braces were preserved without modification.
* **Polish Numeral Inflection Handling:** Rather than writing rigid singular/plural verb-noun phrases that break when `{count} = 1` (e.g., *"Pozostało 1 kredytów"*), dynamic counters were localized using colon-separated label structures (`Aktualne zużycie minut transkrypcji: {used} z {limit}`), ensuring grammatical correctness across all numeric values.

## 8. Terminology Management

Project glossaries are documented in [`docs/glossary.md`](docs/glossary.md).
* **Set A (Baseline $\rightarrow$ Revised):** In the initial baseline, `workspace` was translated as *obszar roboczy* in the UI strings but listed as *przestrzeń robocza* in the glossary (`4/5` glossary alignment). During the workshop revision, terminology was unified across all `11` strings (`5/5` glossary alignment). A debatable terminology choice (`prompt` $\rightarrow$ *wiersz poleceń*) is explicitly documented with alternatives in `docs/glossary.md`.
* **Set B (Independent Retest):** All `4` glossary terms (`recording`, `transcript`, `speaker label`, `timestamp`) were applied with `100%` consistency (`4/4` terms) across all `10` UI strings.

## 9. Baseline Assessment vs. Independent Retest

To maintain strict evidentiary integrity, baseline scores and retest scores are reported separately on their respective datasets:

| Stage | Dataset | Scope | Evaluator Score | Key Outcome |
| :--- | :--- | :--- | :---: | :--- |
| **1. Baseline Assessment** | Set A (*TaskFlow AI*, synthetic) | 11 strings (unassisted) | **2.0 / 4.0 (50%)** | Identified critical placeholder translation bug (`{ilość}`), numeral inflection error, glossary mismatch, and spelling typos. |
| **2. Remediation Workshop** | Set A (*TaskFlow AI*, synthetic) | 11 strings (guided revision) | *Qualitative audit* | Resolved placeholder protection (`{count}`), numeral phrasing, and glossary consistency; minor punctuation item noted on string `A-02`. |
| **3. Independent Retest** | Set B (*VoiceScribe QA*, synthetic) | 10 new strings (unassisted) | **3.0 / 4.0 (75%)** | **PASSED.** Zero placeholder or glossary errors (`2/2` variables, `4/4` terms); minor residual lexical/spelling issues documented. |

Full rubric breakdowns and residual defect logs are documented in [`docs/qa-results.md`](docs/qa-results.md).

## 10. Results

* **Measurable Improvement in Technical & Terminological QA:** Placeholder preservation improved from `0/1` (`0%`) in Set A baseline to `2/2` (`100%`) in Set B retest. Glossary alignment improved from `4/5` (`80%`) in Set A baseline to `5/5` (`100%`) in Set A revised and `4/4` (`100%`) in Set B retest.
* **Residual Defects Transparently Logged:** Even in the passed `3.0/4.0` retest, `3` non-critical linguistic/terminological issues were identified during audit: a logical pleonasm in `B-02` (*"segmentacja mówców zostaje automatycznie podzielona"*), a term mismatch in `B-04` (*"Przesył zakończony"* instead of *"Eksport zakończony"*), and a split negative particle typo plus overly formal register in `B-05` (*"Nie poprawny..."*, *"Proszę przesłać..."*).

## 11. Key Localization Decisions

1. **Label-Style Counters for Inflection Safety (`A-09` Revised & `B-09` Retest):** Converted English full-sentence counters (*"You have {used} of {limit} transcription minutes"*) into structured Polish labels (*"Aktualne zużycie minut transkrypcji: {used} z {limit}"*) to avoid grammatical clashes between `1`, `2–4`, and `5+` forms.
2. **Impersonal Status Badges (`A-04`):** Localized *"Draft saved just now"* as concise, impersonal *"Zapisano szkic"* without a trailing period, matching standard Polish SaaS UI conventions.
3. **Context-Driven Term Selection for `transcript` (`B-03`, `B-06`, `B-07`):** Selected *zapis* over *transkrypcja* based on bilingual dictionary verification and UI conciseness across buttons, placeholders, and modal dialogs.

## 12. Limitations

* **Text-Only Environment (No Visual UI Rendering):** All work was performed on structured text strings annotated with component tags rather than inside a live application or visual CAT preview. Actual button widths, text truncation, line wrapping, and runtime variable interpolation were not tested.
* **No Character Length Constraints Provided:** Source specifications did not define maximum character limits per UI element.
* **Synthetic Datasets:** Both *TaskFlow AI* and *VoiceScribe QA* are fictional demonstration scenarios rather than commercial software products.

## 13. Human-in-the-Loop Workflow

This project followed a transparent **Human-in-the-Loop** learning and QA model:
* **Human Contributor:** Executed all initial translations, terminology research (using PWN/Diki bilingual dictionaries), workshop revisions, retest translations, and client defense responses manually without machine translation or AI text generators.
* **AI Examiner & QA Reviewer (Gemini):** Acted strictly as rubric designer, baseline defect auditor, workshop coach (providing structured checklists and tiered hints without supplying ready-made translations), and retest evaluator.

Detailed role separation is documented in [`docs/ai-transparency.md`](docs/ai-transparency.md).

## 14. Skills Demonstrated

* English-to-Polish (`EN–PL`) UI and SaaS localization
* Technical placeholder protection (`{variable}`) and Polish numeral inflection handling
* Glossary creation and terminology consistency auditing
* Structured Linguistic QA and defect root-cause reporting
* Transparent Human-in-the-Loop QA documentation
