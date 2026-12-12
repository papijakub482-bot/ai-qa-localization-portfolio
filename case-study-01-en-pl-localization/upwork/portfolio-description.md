# Upwork Portfolio Entry — Draft

**Status:** `VERIFIED — PORTFOLIO CASE STUDY`  
**Label:** `Personal Demonstration Project — Human-in-the-Loop`

---

### Project Title
**EN–PL Software & AI Interface Localization — Linguistic & Functional QA**

### Project Overview
A structured English-to-Polish (`EN–PL`) UI localization and quality assurance demonstration project covering `21` synthetic SaaS and AI audio-transcription interface strings (*TaskFlow AI* and *VoiceScribe QA* test scenarios). The project demonstrates practical capability in protecting dynamic code placeholders, resolving Polish numeral inflection challenges, enforcing glossary consistency, and conducting structured Linguistic QA.

### Scope of Work
* **Dataset A (`11` strings — Baseline & Remediation):** Localized primary CTA buttons, tooltips, input placeholders, status badges, error banners, modal confirmations, empty states, and a dynamic credit counter (`{count}`).
* **Dataset B (`10` strings — Independent Verification Retest):** Localized an unseen set of AI audio-workflow UI strings including multi-variable usage counters (`{used}`, `{limit}`), speaker diarization labels, and export/upload status messages.
* **Terminology Governance:** Built and enforced two project mini-glossaries (`5` terms in Set A; `4` terms in Set B) verified against bilingual dictionaries (`PWN`/`Diki`).

### Key QA Issues Identified & Resolved
* **Code Placeholder Protection:** Identified and corrected a critical baseline defect where `{count}` was translated into `{ilość}`; achieved `2/2` (`100%`) intact variable preservation (`{used}`, `{limit}`) in the independent verification retest.
* **Polish Numeral Inflection Safety:** Replaced rigid singular/plural verb structures with colon-delimited label phrasing (`Aktualne zużycie minut transkrypcji: {used} z {limit}`) so UI counters render grammatically across `0`, `1`, `2–4`, and `5+` values without complex ICU rules.
* **Terminology & Punctuation Consistency:** Resolved glossary drift between `obszar roboczy` and `przestrzeń robocza` (`5/5` consistency post-revision; `4/4` in retest) and standardized UI punctuation rules (omitting trailing periods on buttons/badges while preserving ellipses in placeholders and periods in modal texts).

### Methodology & Human-in-the-Loop Transparency
* **Human Execution:** All baseline translations, dictionary checks, workshop revisions, retest translations, and reverse-order self-QA passes were executed manually without machine translation or AI text generation.
* **AI QA Auditing:** Gemini served strictly as an external rubric examiner and QA auditor to log baseline defects (`2.0/4`), guide remediation checklists, and validate the independent retest (`3.0/4 — PASSED`).
* **Transparent Limitations:** Work was performed on text-only string sets with component tags rather than live visual UI screenshots; runtime truncation and character limits were outside the test scope.

### Verified Outcomes
* **Baseline Assessment (Set A):** `2.0 / 4.0` (50%) — Initial diagnostic benchmark.
* **Independent Verification Retest (Set B):** `3.0 / 4.0` (75%) — `PASSED` (`2/2` technical variables intact, `4/4` glossary terms consistent; minor residual style/spelling notes transparently documented in repository).

### Repository & Artifacts
* **GitHub Portfolio Repository:** https://github.com/papijakub482-bot/ai-qa-localization-portfolio/tree/main/case-study-01-en-pl-localization
* **Included Files:** `README.md`, `data/localization.csv`, `docs/glossary.md`, `docs/qa-checklist.md`, `docs/qa-results.md`, `docs/methodology.md`, `docs/ai-transparency.md`
