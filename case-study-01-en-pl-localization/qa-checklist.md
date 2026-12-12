# EN–PL Localization QA Checklist

**Project:** EN–PL Software & AI Interface Localization (`Personal Demonstration Project — Human-in-the-Loop`)  
**Purpose:** Standardizes pre-delivery self-QA and post-delivery audit verification. Explicitly separates rules applied during this project from recommended production extensions.

---

## Part A: QA Rules Applied in This Project

### 1. Instruction & Context Compliance
- [x] Verify that every string matches its annotated UI component type (`Button`, `Tooltip`, `Placeholder`, `Status badge`, `Error banner`, `Modal`).
- [x] Verify that no machine translation or AI text generation was used during unassisted diagnostic and retest phases.
- [x] Ensure all mandatory deliverables (translated strings, glossary, self-QA notes) are included.

### 2. Technical Placeholders & Variables
- [x] Confirm exact preservation of placeholder names, spelling, and casing (e.g., `{count}`, `{used}`, `{limit}` — never translated into Polish such as `{ilość}`).
- [x] Confirm intact curly braces `{}` with no added internal spaces or broken syntax.
- [x] Verify logical placement of variables within the Polish sentence structure.

### 3. Polish Numeral Inflection Handling
- [x] Test string readability mentally with `0`, `1`, `2`, `5`, and `21` substituted into numeric placeholders.
- [x] Where ICU plural forms are unavailable, restructure numeric sentences into inflection-safe colon labels (e.g., `Aktualne zużycie minut transkrypcji: {used} z {limit}`) to avoid `1 kredytów` grammatical errors.

### 4. Terminology & Glossary Consistency
- [x] Cross-check every glossary term against all occurrences in the target string set (`5/5` in Set A revised; `4/4` in Set B retest).
- [x] Verify ambiguous terms (`transcript`, `free`, `export`) against surrounding strings and bilingual dictionaries rather than guessing in isolation.

### 5. UI Register & Syntactic Naturalness
- [x] Use concise imperative or infinitive forms for action buttons and modal confirmations (`Utwórz`, `Prześlij`, `Odrzuć`, `Usunąć...?`).
- [x] Use impersonal constructions for system status badges (`Zapisano szkic`).
- [x] Remove unnecessary English possessive pronouns (`your` $\rightarrow$ *twoje/swoje*) where Polish context makes ownership obvious.
- [x] Avoid literal syntactic calques and logical pleonasms (e.g., avoid *"segmentacja ... zostaje podzielona"*).

### 6. UI Punctuation Conventions
- [x] Omit trailing periods on CTA buttons, status badges, dynamic label counters, and empty-state headlines.
- [x] Preserve trailing periods on full descriptive sentences in tooltips, error banners, and modal body texts.
- [x] Preserve trailing ellipses (`...` or `…`) on input field placeholders.
- [x] Insert mandatory Polish commas before subordinating conjunctions (`aby`, `by`, `żeby`, `ponieważ`).
- [x] Omit commas after short introductory prepositional phrases that lack a verb (e.g., `Po opuszczeniu tej strony wszelkie...`).

### 7. Grammar & Orthography
- [x] Verify verb conjugations (e.g., `przechowują`, never `przechowywują`).
- [x] Verify joint spelling of the negative particle `nie` with adjectives and adverbs in the positive degree (`niepoprawny`, `niezapisany` — never `nie poprawny`).

### 8. Final Reverse-Order Self-QA
- [x] Read all target Polish strings from the last string to the first (`N` $\rightarrow$ `1`) without looking at the English source to break visual familiarity and catch typos (`permamentie`, `niezapisny`) and double spaces.

---

## Part B: Additional Recommendations for Production Environments (Not Executed Here)

The following steps are standard in commercial software localization pipelines and are recommended when moving beyond text-only demonstration datasets:

- [ ] **ICU MessageFormat Validation:** Implement and test full Polish plural categories (`one`, `few`, `many`, `other`) when strings are integrated into ICU-enabled JSON/ARB/XLIFF files.
- [ ] **Visual UI / Screenshot QA:** Inspect localized strings inside a staging build or Figma mockups to verify button widths, mobile wrapping, and absence of text truncation (`...`).
- [ ] **Automated LQA Linting:** Run automated checks (e.g., Xbench, QA Distiller, or custom Python regex scripts) to validate placeholder parity, double spaces, and glossary adherence at scale.
- [ ] **Character Limit Enforcement:** Validate target string lengths against strict database or UI pixel/character budgets when provided by the client.
