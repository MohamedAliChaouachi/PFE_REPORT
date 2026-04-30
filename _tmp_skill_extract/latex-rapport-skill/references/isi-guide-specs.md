# ISI Guide de Rédaction — Complete Formatting Specifications

Source: "Guide de Rédaction Des Mémoires, Stages SFE/PFE, et Stages Ouvriers"
by Sonia ZAOUALI, ISI / Université de Tunis El Manar, 2021–2022.

This file contains every actionable formatting rule extracted from the guide.
When in doubt, this file is authoritative.

---

## Table of Contents
1. [Paper and Binding](#1-paper-and-binding)
2. [Fonts and Typography](#2-fonts-and-typography)
3. [Margins and Layout](#3-margins-and-layout)
4. [Pagination](#4-pagination)
5. [Punctuation Rules (French)](#5-punctuation-rules-french)
6. [Document Structure and Order](#6-document-structure-and-order)
7. [Cover Page (Page de Garde)](#7-cover-page)
8. [Signatures Page](#8-signatures-page)
9. [Dedications](#9-dedications)
10. [Acknowledgments](#10-acknowledgments)
11. [Table of Contents](#11-table-of-contents)
12. [Lists of Figures, Tables, Abbreviations](#12-lists-of-figures-tables-abbreviations)
13. [Introduction Générale](#13-introduction-générale)
14. [Chapters](#14-chapters)
15. [Conclusion Générale](#15-conclusion-générale)
16. [Bibliography](#16-bibliography)
17. [Appendices](#17-appendices)
18. [Abstracts Page (4th Cover)](#18-abstracts-page)
19. [General Writing Advice](#19-general-writing-advice)
20. [Plagiarism Policy](#20-plagiarism-policy)

---

## 1. Paper and Binding

- White A4 paper, uniform dimension
- Print **recto only** (single-sided)
- Assembled with **hot binding** (reliure à chaud)
- Target length: approximately **60 pages** (can exceed depending on project scope)
- Convert to PDF before printing to avoid layout shifts
- LaTeX recommended as an alternative to Word (produces perfect layout)

## 2. Fonts and Typography

### Body text
- **Font**: Times New Roman, 12pt
- **Line spacing**: 1.5
- **Alignment**: Justified (both sides)
- Avoid: underline, bold in body text, excessive italics
- Italics reserved for: citations, foreign words

### Title hierarchy
| Level | Content | Font | Size | Style |
|-------|---------|------|------|-------|
| Title 1 (chapter) | `Chapitre X: Titre` | Arial | 14pt | Bold |
| Title 2 (section) | `X.Y Titre` | Arial | 13pt | Bold |
| Title 3 (subsection) | `X.Y.Z Titre` | Arial | 12pt | Bold |

- All titles at the same level must share identical font and size
- Use Word/LaTeX heading styles (Titre 1, Titre 2, Titre 3) for auto-generation of ToC
- Maximum **4 levels** of nesting: `1`, `1.1`, `1.1.1`, `1.1.1.1`
- **No Roman numerals** for numbering
- **No orphan titles**: if you have `2.1`, you must also have `2.2`
- **No gaps**: don't jump from `2.1` to `2.3` without `2.2`
- Numbers in ToC must match numbers in the body

### LaTeX implementation
- Times: `newtxtext` + `newtxmath` (or `mathptmx`)
- Arial substitute: `helvet` package (`\sffamily` for sans-serif)
- Use `titlesec` package to configure chapter/section/subsection formatting

## 3. Margins and Layout

- **Top**: 2 cm
- **Bottom**: 2 cm
- **Right**: 2 cm
- **Left**: 2.5 cm to 3 cm (extra 0.5–1 cm for binding)
- **Header distance from edge**: 1.5 cm
- **Footer distance from edge**: 1.5 cm

If text is placed in the header/footer, ensure no linguistic errors. You may include the current chapter/section name.

### LaTeX `geometry` package:
```latex
\usepackage[a4paper,
  top=2cm, bottom=2cm, left=3cm, right=2cm,
  headheight=1.5cm, footskip=1.5cm
]{geometry}
```

## 4. Pagination

- Page number position: **bottom right corner**
- Number stands alone — no dots, dashes, or parentheses
- **Arabic numerals** (1, 2, 3…) from Introduction Générale (= page 1) to end of report
- Numbering is **continuous through appendices**
- Front matter pages (cover, signatures, dedications, acknowledgments, ToC, lists) carry **no visible page number**

### LaTeX implementation:
```latex
% Front matter: suppress page numbers
\pagenumbering{gobble}

% At Introduction Générale:
\pagenumbering{arabic}
\setcounter{page}{1}

% Use fancyhdr for bottom-right numbering
\pagestyle{fancy}
\fancyhf{}
\fancyfoot[R]{\thepage}
\renewcommand{\headrulewidth}{0pt}
```

## 5. Punctuation Rules (French)

These apply when writing in French. The `babel` package with `french` option handles most automatically.

- **Simple signs** (period `.`, comma `,`, ellipsis `...`): space after only
- **Double signs** (colon `:`, semicolon `;`, exclamation `!`, question `?`): thin space before AND space after
- **Guillemets** `« »` and parentheses `( )`: space before opening, space after closing, no space inside
- **Hyphen** `-`: no space before or after
- **Apostrophe** `'`: no space before or after
- **Dash for enumeration**: space after only
- **Never** write `etc...` — use either `etc.` or `…` but not both

### LaTeX:
- French: `\usepackage[french]{babel}` inserts correct thin spaces automatically
- English: standard English spacing rules apply; no thin spaces needed

## 6. Document Structure and Order

The report must contain these elements **in this exact order**:

1. **Cover page** (page de garde) — thick card stock, neutral color
2. *Blank page*
3. **Internal title page** — identical content to cover, normal white paper, black & white
4. **Signatures page**
5. **Dedications page** (optional)
6. **Acknowledgments page**
7. **Table of Contents**
8. **List of tables** (if >3 tables)
9. **List of figures** (if >3 figures)
10. **List of abbreviations/acronyms** (if >5 terms, alphabetical order)
11. **Introduction Générale** ← page 1
12. **Chapters** (each with partial intro and partial conclusion)
13. **Conclusion Générale**
14. **Bibliography**
15. **Appendices**
16. **Abstracts page** (4ème de couverture / back cover)

## 7. Cover Page

Must include:
- ISI logo (top left)
- Tunisian Republic emblem (top center)
- University of Tunis El Manar / ISI name (top right, in Arabic)
- Report type (e.g., "Rapport de Projet de Fin d'Études")
- Degree pursued (e.g., "en vue de l'obtention du diplôme national d'ingénieur")
- Specialization
- **Project title** — must accurately reflect the work done
- Author name(s)
- Academic supervisor name
- Professional supervisor name and company
- Academic year

Rules:
- No formatting errors or typos on cover page — special attention required
- Printed on **thick colored card stock** (white or sober color)
- No page number
- Followed by a blank page, then an identical internal title page on normal paper (also no page number)

## 8. Signatures Page

Contains authorization statements from both supervisors:

> "J'autorise l'étudiant à faire le dépôt de son rapport."

For each supervisor:
- Full name (Prénom NOM)
- Location and date
- Signature (and stamp for professional supervisor)

## 9. Dedications

- **Optional**
- Personal: address to parents, family, friends
- Use "Je" (first person singular)
- Free font and size — but keep it restrained
- No page number

## 10. Acknowledgments

- Thank: host company officials, academic supervisor, professional supervisor, anyone who contributed
- Avoid overly elaborate or overly warm formulas — sober is best
- Vary sentence structures, be sincere
- Use "Je" (first person singular)
- Free format, but follow presentation norms for names (Prénom NOM)
- No page number

## 11. Table of Contents

- Auto-generated from heading styles
- Maximum 4 levels of detail
- Must faithfully reproduce all titles and page numbers from the body
- **Exclude** from ToC: dedications, acknowledgments, list of tables, list of figures
- **Include** in ToC: appendices (with page numbers)
- The ToC page itself has no page number
- Must be clear enough that a reader can understand the project structure from it alone

Note: A **sommaire** (brief overview at the start) is different from a **table des matières** (detailed, at the end). If you include a sommaire, you must also add a detailed table des matières at the end.

## 12. Lists of Figures, Tables, Abbreviations

### Tables
- Required if report has more than 3 tables
- Placed after Table of Contents
- Each table has: number and title
- Numbering: `Tableau X.Y` where X = chapter, Y = sequential order in that chapter
- Caption: **above the table, left-aligned**
- Caption format: `Tableau 2.4:` in bold 11pt Times + caption text in regular 11pt Times
- Reference in text: "as shown in Tableau 2.4" or "see Tableau 2.4"

### Figures
- Required if report has more than 3 figures
- Same numbering scheme: `Figure X.Y`
- Caption: **below the figure, centered**
- Caption format: `Figure 3.1:` in bold 11pt Times + caption text in regular 11pt Times
- Reference in text: "as shown in Figure 3.1" — **never** "the figure below" or "the figure above"
- Always cite the source if you are not the author of the illustration
- Figures must be clear and readable

### Abbreviations/Acronyms
- Alphabetical list with definitions
- Only required if more than 5 terms are used
- Every abbreviation must be defined at first use in the text

### LaTeX implementation:
```latex
% Auto-generated lists
\listoftables
\listoffigures

% For abbreviations, use the glossaries or nomencl package
\usepackage[acronym, nonumberlist]{glossaries}
\makeglossaries

% Caption formatting
\usepackage{caption}
\captionsetup[figure]{position=below, justification=centering,
  labelfont=bf, font={small}, labelsep=colon}
\captionsetup[table]{position=above, justification=raggedright,
  singlelinecheck=false, labelfont=bf, font={small}, labelsep=colon}

% Number by chapter
\counterwithin{figure}{chapter}
\counterwithin{table}{chapter}
```

## 13. Introduction Générale

- Length: **1 to 3 pages**
- Written **last** (after structuring the entire report)
- Can be written alongside the conclusion
- Serves as a "reading guide" for the report
- Use "nous" (editorial we) starting from the introduction

Must contain:
1. Project context and domain (e.g., cybersecurity, AI, IoT)
2. Brief presentation of the host company and its field
3. Project objectives: justify the topic, state the problem, indicate methods/tools and why
4. Interest and significance of the topic
5. Report plan announcement — written in **prose** (not bullet points), using **future tense**

## 14. Chapters

- Divided into chapters
- Each chapter has:
  - **Partial introduction**: announces what the chapter covers
  - **Body**: the content
  - **Partial conclusion**: synthesizes the chapter, transitions to the next one
- Chapters should be **balanced in page count**
- All borrowed ideas must include bibliographic reference: `[1]`, `[2]` etc.

Content expectations:
- Present the mission, objectives, challenges
- Describe the work environment
- Explain methods used and results obtained
- **Clearly distinguish personal contributions** from existing work
- If comparing techniques/tools, provide structured comparison and justify choices
- List parameters that affect results
- Be **objective** — avoid excessive superlatives and positively connotated marketing language
- **Never complain** about difficulties — an engineer resolves problems
- Avoid mentioning concepts you don't fully understand

The partial conclusions are used to draft the report abstract.

## 15. Conclusion Générale

- Length: **maximum 1 page**
- Must mirror the introduction (parallel structure)
- **No new results or interpretations**

Must contain:
1. Very brief summary of the work
2. Recall of project objectives (from the introduction)
3. Professional assessment: objectives achieved vs. not achieved; synthesis of partial conclusions
4. Personal takeaways from the experience (human dimension)
5. Limitations and future perspectives

## 16. Bibliography

- Listed in **order of appearance** in the text (not alphabetical)
- Contains all sources referenced in the text
- Includes: theses, memoirs, books, articles, PFE reports, reference manuals, reliable web sources
- No need to separate bibliography and webography
- Preferred styles: **APA**, **Chicago**, or **ISO-690**
- Tools: Zotero (free), EndNote (paid), or BibTeX/BibLaTeX

### LaTeX implementation:
```latex
% For bracket-style [1] numbering in order of appearance:
\bibliographystyle{unsrt}  % or IEEEtran
\bibliography{backmatter/bibliography}

% Or with biblatex for more control:
\usepackage[backend=biber, style=numeric, sorting=none]{biblatex}
\addbibresource{backmatter/bibliography.bib}
% ... at end of document:
\printbibliography
```

## 17. Appendices

- Placed **after the bibliography**
- Numbered with titles: Annexe 1, Annexe 2, etc. (or Appendix A, B, etc. in English)
- Contain overly detailed information or supplementary material
- **Must appear in the Table of Contents** with page numbers
- Page numbering continues from the main body

## 18. Abstracts Page

- Printed on the **back cover** (4ème de couverture)
- Three versions: **Arabic**, **French**, **English**
- Each abstract recalls main objectives and achievements
- Each accompanied by approximately **5 keywords**
- English and Arabic versions must be faithful translations of the French version
- Do **not** use raw Google Translate output — use DeepL/Reverso then rephrase manually
- At bottom of page: ISI name and address, company name and address, phone numbers, email addresses

## 19. General Writing Advice

- Title must accurately reflect the work — a poor title degrades the entire report
- Every written word must be explainable and justifiable (jury can ask about anything)
- Avoid spoken language and spelling errors
- Keep sentences short — avoid 10-line sentences with many commas
- Define all acronyms at first use; only common abbreviations may be used without definition
- Avoid foreign words that have French equivalents (if writing in French)
- Avoid familiar/colloquial expressions
- Check page breaks — pages should be balanced
- No unconstructive value judgments or criticism
- Proofread methodically: first for meaning, then for spelling/typos
- Have others proofread your work
- Automatic spell-checkers don't catch everything

### ERRATUM
If errors are discovered after printing and distribution, you may prepare an erratum document — but only if the error could impair understanding of the work.

### Journal de stage
A stage journal (daily log) is required by ISI — fill in the required model.

## 20. Plagiarism Policy

Plagiarism is fraud. ISI uses detection software. Penalties: report rejection, postponement, or university expulsion.

What counts as plagiarism:
- Copying text without quotation marks and/or without citing the source
- Inserting images, graphs, data from external sources without indicating provenance
- Paraphrasing an idea without citing the original author
- Translating text (partially or fully) without mentioning the source
- Submitting someone else's work as your own (even with their consent)

To avoid plagiarism: always cite sources, use quotation marks for direct quotes, paraphrase in your own words with attribution. Refer to ISI courses on academic integrity.
