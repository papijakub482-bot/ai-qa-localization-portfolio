# Quality Assurance & Evaluation Results

**Project:** EN–PL Software & AI Interface Localization (`Personal Demonstration Project — Human-in-the-Loop`)  
**Evaluation Scale:** `0–4` Program Competency Rubric  
**Important Methodological Note:** Set A (`11` strings) and Set B (`10` strings) are two distinct datasets. Results from Set B represent an independent verification retest on new material, not a direct score recalculation on Set A.

---

## 1. Stage 1 — Baseline Assessment (`Set A`: *TaskFlow AI*, 11 Strings)

**Execution Conditions:** Performed 100% independently without AI assistance, dictionaries, or prior checklists.  
**Overall Baseline Score:** **`2.0 / 4.0` (50%)** — *Level 2: Independent execution of simple tasks, requiring structured QA checklist enforcement.*

### Rubric Breakdown (Baseline)
| Assessment Dimension | Score | Evidence & Rationale |
| :--- | :---: | :--- |
| **Accuracy & Output Quality** | `2.0 / 4.0` | Strong comprehension of English source meaning (`A-04`, `A-05`, `A-08`), degraded by 3 spelling typos (`przechowywują`, `niezapisny`, `permamentie`), missing subordinate commas (`A-03`, `A-11`), and syntactic calques (`A-02`, `A-11`). |
| **Localization Process Knowledge** | `2.0 / 4.0` | Good grasp of UI register for badges and modals, but violated critical technical localization rules by translating `{count}` into `{ilość}` (`A-09`), failing to handle Polish numeral inflection, and allowing glossary drift (`4/5` terms aligned). |
| **Autonomy** | `3.0 / 4.0` | Completed all 11 strings, mini-glossary, and decision rationales independently without external hints. |
| **Decision Justification** | `3.0 / 4.0` | Provided logical explanations for impersonal status phrasing (`Zapisano szkic`) and error message register (`A-05`). |
| **Self-QA & Defect Detection** | `1.5 / 4.0` | Absence of a pre-delivery proofreading pass allowed visible spelling errors and glossary mismatch (`obszar roboczy` vs `przestrzeń robocza`) to remain in the submission. |

### Critical & Major Defects Logged in Set A Baseline
1. **Placeholder Corruption (`A-09` — Critical):** Translated variable `{count}` into `{ilość}`, breaking runtime variable binding.
2. **Polish Pluralization Clash (`A-09` — Major):** Phrasing *"Pozostało ci {ilość} kredytów"* produces an ungrammatical string when the variable equals `1` (*"1 kredytów"*).
3. **Glossary Mismatch (`A-01`, `A-02` — Major):** Used *obszar roboczy* in UI strings while defining `workspace -> przestrzeń robocza` in the project glossary (`4/5` consistency).
4. **Spelling & Grammar Defects (`A-02`, `A-06`, `A-07` — Major):** Non-standard verb form *przechowywują*, typo *niezapisny*, and typo *permamentie*.
5. **Punctuation Omissions (`A-02`, `A-03`, `A-11` — Minor):** Missing trailing period in tooltip (`A-02`), missing ellipsis in placeholder (`A-03`), and missing commas before *by/aby*.

---

## 2. Stage 2 — Remediation Workshop (`Set A`: Guided Revision)

**Execution Conditions:** Human-executed revisions guided by a 5-point diagnostic audit, tiered hints (without ready-made translations), and a structured self-QA checklist.

### Summary of Applied Fixes on Set A
* **Technical Variable Restored (`A-09-REV`):** Reverted `{ilość}` back to `{count}` (`1/1` intact) and redesigned the string as an inflection-safe label (`Pozostałe kredyty AI w tym miesiącu do wykorzystania: {count}`).
* **Glossary Unified (`A-01-REV`, `A-02-REV`):** Aligned all `11` strings with the 5-term glossary (`5/5` consistency).
* **Spelling & Comma Errors Resolved (`A-03-REV`, `A-06-REV`, `A-07-REV`, `A-11-REV`):** Corrected *niezapisany*, *trwale*, verb conjugation *przechowywać*, subordinate commas before *by/aby*, and restored the ellipsis in `A-03-REV`.
* **Remaining Workshop Note (`A-02-REV`):** In the final workshop iteration, string `A-02-REV` retained a singular noun shift (*"W przestrzeni roboczej..."* instead of plural *"Workspaces..."*) and omitted the trailing period; this was logged before advancing to the independent retest.

---

## 3. Stage 3 — Independent Verification Retest (`Set B`: *VoiceScribe QA*, 10 New Strings)

**Execution Conditions:** Performed independently on a completely new 10-string dataset without AI text generation; bilingual dictionary lookup (`PWN/Diki`) was used to verify ambiguous terms (`transcript`), and the reverse-order self-QA checklist was applied prior to submission.  
**Overall Retest Score:** **`3.0 / 4.0` (75%) — `PASSED`** *(Threshold for Portfolio Readiness: `3.0 / 4.0`)*.

### Rubric Breakdown (Retest vs. Baseline Reference)
| Assessment Dimension | Baseline (`Set A`) | Retest (`Set B`) | Delta | Verified Evidence in Set B |
| :--- | :---: | :---: | :---: | :--- |
| **Placeholder & Inflection Protection** | `1.0 / 4.0` | **`4.0 / 4.0`** | `+3.0` | `2/2` variables (`{used}`, `{limit}`) preserved intact in `B-09`; label syntax prevents singular/plural inflection errors. |
| **Terminology & Glossary Consistency** | `2.0 / 4.0` | **`4.0 / 4.0`** | `+2.0` | `4/4` glossary terms (`nagranie`, `zapis`, `oznaczenie mówcy`, `znacznik czasowy`) applied consistently across all `10` strings. |
| **UI Punctuation Conventions** | `2.0 / 4.0` | **`3.5 / 4.0`** | `+1.5` | Clean omission of trailing periods on CTAs (`B-01`, `B-08`), badge (`B-04`), and headline (`B-10`); preserved ellipsis in `B-03` and periods in `B-02`, `B-05`, `B-07`. |
| **Semantic Accuracy & Polish Style** | `2.5 / 4.0` | **`2.5 / 4.0`** | `0.0` | Accurate core meaning across `10/10` strings, but held back by pleonasm in `B-02`, term choice in `B-04`, and formal register in `B-05`. |
| **Spelling & Self-QA Control** | `1.5 / 4.0` | **`2.5 / 4.0`** | `+1.0` | Zero typos in `9/10` strings; 1 orthographic error (`Nie poprawny` in `B-05`) escaped final review. |
| **OVERALL SCORE** | **`2.0 / 4.0` (50%)** | **`3.0 / 4.0` (75%)** | **`+1.0`** | **PASSED — Verified improvement in technical and terminological QA.** |

### Residual Defects Identified in Set B Retest (Transparent Audit Log)
1. **Logical Pleonasm (`B-02` — Minor):** Translated *"Recordings are automatically split into speaker segments"* as *"Po przesłaniu nagrań segmentacja mówców zostaje automatycznie podzielona"* ("segmentation is split" is redundant; recordings are split into segments).
2. **Terminology / Semantic Mismatch (`B-04` — Minor):** Translated *"Export completed"* as *"Przesył zakończony"* (*transfer/upload completed*) instead of standard *"Eksport zakończony"*.
3. **Orthography & Register Mismatch (`B-05` — Defect):** Wrote *"Nie poprawny"* separately instead of *"Niepoprawny"* (or *"Nieobsługiwany"* for *not supported*), and shifted to an overly formal *"Proszę przesłać..."* despite using direct imperative *"Prześlij..."* in `B-01`.

---

## 4. Client Defense Simulation

Following the retest, a 4-question simulated Product Manager interview was conducted covering variable protection, glossary governance, UI punctuation rules, and visual-context limitations. After refining the explanation of glossary overrides (`free` $\rightarrow$ *wolny/darmowy*) and acknowledging that text-only localization carries real risks of UI truncation and ambiguity, the defense review was marked **`PASSED`**.
