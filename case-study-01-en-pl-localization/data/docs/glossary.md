# Project Terminology Glossary (`EN–PL`)

**Project:** EN–PL Software & AI Interface Localization (`Personal Demonstration Project — Human-in-the-Loop`)  
**Scope:** Covers only terms explicitly defined and used across **Set A** (*TaskFlow AI*, synthetic) and **Set B** (*VoiceScribe QA*, synthetic).

---

## 1. Set A Glossary (*TaskFlow AI* — Synthetic UI Scenario)

| English Term | Final Polish Equivalent | UI Context | Rationale & Audit Notes | Recommended Alternatives | Consistency Rule |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **workspace** | **przestrzeń robocza** | CTA button (`A-01`), Tooltip (`A-02`) | Standard Polish SaaS equivalent for isolated team environments. *Audit note:* In the initial baseline test (`2.0/4`), the user wrote *obszar roboczy* in the strings while listing *przestrzeń robocza* in the glossary. Unified to *przestrzeń robocza* during the remediation workshop (`5/5` consistency). | `obszar roboczy` (equally valid in Polish UI, provided it is used consistently everywhere) | Use `przestrzeń robocza` across all navigation items, buttons, and tooltips; never mix with `obszar roboczy` in the same product. |
| **prompt** | **wiersz poleceń** *(revised)* / **polecenie** *(baseline)* | Tooltip (`A-02`), Input placeholder (`A-03`), Modal (`A-07`), Empty state (`A-11`) | In the workshop revision, the user chose *wiersz poleceń* to distinguish an AI input field from general commands and applied it consistently across all 4 occurrences. *Critical QA note:* In Polish IT terminology, *wiersz poleceń* standardly refers to a system terminal (CLI / Command Prompt), making it a debatable choice for a generative AI text box. | `polecenie` (recommended for general SaaS users) or `prompt` (accepted loanword in Polish AI tools) | Maintain one term per product; if targeting non-technical SaaS users, prefer `polecenie` over `wiersz poleceń`. |
| **summary** | **podsumowanie** | Input placeholder (`A-03`), Error banner (`A-05`), Empty state (`A-10`) | Direct, unambiguous Polish equivalent for AI-generated meeting summaries. Used consistently across all 3 occurrences in both baseline and revised sets. | `streszczenie` (more literary/editorial; less common in SaaS) | Use `podsumowanie` (plural: `podsumowania`) in all headings, status messages, and CTAs. |
| **credits** | **kredyty** | Billing counter (`A-09`) | Standard SaaS billing unit in Polish AI platforms. Paired with a label-style counter (`Pozostałe kredyty AI... : {count}`) to prevent inflection errors between `1 kredyt`, `2–4 kredyty`, and `5+ kredytów`. | `punkty` or `żetony` (only if the source product uses *points* or *tokens*) | Always preserve the plural noun `kredyty` in label-style counters unless explicit ICU plural rules are supported. |
| **draft** | **szkic** | Status badge (`A-04`), Modal title (`A-06`) | Concise, idiomatic Polish UI term for unsaved or auto-saved working items. Used consistently in both baseline and revised sets. | `wersja robocza` (too long for compact status badges) | Use `szkic` in compact UI badges, modal titles, and action buttons. |

---

## 2. Set B Glossary (*VoiceScribe QA* — Synthetic UI Scenario)

| English Term | Polish Equivalent | UI Context | Rationale & Audit Notes | Recommended Alternatives | Consistency Rule |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **recording** | **nagranie** | Primary CTA (`B-01`), Tooltip (`B-02`), Empty state (`B-10`) | Exact, unambiguous Polish equivalent for uploaded audio files. Applied with `100%` consistency across all 3 occurrences (`B-01`, `B-02`, `B-10`). | `plik audio` (only when referring strictly to file format validation) | Use `nagranie` (plural: `nagrania`) for user-facing media objects. |
| **transcript** | **zapis** | Search placeholder (`B-03`), Modal title (`B-06`) | Selected by the translator after bilingual dictionary verification to keep UI controls concise and avoid repetitive phrasing alongside *minuty transkrypcji* (`B-09`). Applied consistently in both UI occurrences (`B-03`, `B-06`). | `transkrypcja` (more explicit in specialized transcription tools) | Use `zapis` for the saved text artifact in list/search UI, and `transkrypcja` when referring to the process or billing unit (`minuty transkrypcji`). |
| **speaker label** *(also: speaker tag)* | **oznaczenie mówcy** | Search placeholder (`B-03`), Modal body (`B-07`) | Clearly communicates speaker diarization metadata in Polish without English jargon (*diarization* / *tag*). Applied consistently across both `speaker label` (`B-03`) and `speaker tags` (`B-07`). | `etykieta mówcy` | Use `oznaczenie mówcy` (plural: `oznaczenia mówców`) across search filters, transcripts, and deletion warnings. |
| **timestamp** | **znacznik czasowy** | Modal body (`B-07`) | Standard Polish localization term for timecodes in audio/video QA workflows. | `znacznik czasu` | Use `znacznik czasowy` (plural: `znaczniki czasowe`) consistently in metadata and export settings. |
