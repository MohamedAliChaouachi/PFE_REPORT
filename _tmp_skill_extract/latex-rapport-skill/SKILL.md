---
name: latex-rapport-isi
description: >
  Generate a complete LaTeX thesis/rapport for ISI (Institut Supérieur d'Informatique) final-year IT projects
  (PFE, SFE, PFA, stage ouvrier) using Overleaf, in English or French. Use this skill whenever the user asks to
  create, scaffold, structure, or write a LaTeX rapport, thesis, memoir, or internship report following ISI/Tunisian
  university norms. Also trigger when the user mentions Overleaf + rapport, PFE report template, ISI thesis formatting,
  Times New Roman + LaTeX, or any academic report that must follow the ISI "Guide de Rédaction" by Sonia ZAOUALI.
  Trigger even if the user just says "help me write my PFE report in LaTeX" or "create a thesis template for ISI".
---

# LaTeX Rapport Skill — ISI Norms

This skill produces a ready-to-compile LaTeX project that conforms to the ISI (Institut Supérieur d'Informatique,
Université de Tunis El Manar) formatting guide for PFE/SFE/PFA/memoir reports. The output is designed for Overleaf
but works with any LaTeX distribution.

## When to use

- User wants a LaTeX template or full rapport skeleton for an ISI final-year project
- User needs to format an existing report to ISI norms
- User asks about ISI thesis formatting rules (fonts, margins, pagination, structure)
- User wants to generate individual chapters, front matter, or back matter compliant with the guide

## Key references

Before generating any LaTeX code, **read the detailed spec file**:

```
references/isi-guide-specs.md   — Full formatting rules extracted from the ISI guide
assets/main.tex                 — Starter template (copy and adapt, never use blindly)
```

Always read `references/isi-guide-specs.md` first — it contains every measurement, font size, and structural
requirement. The template in `assets/main.tex` is a starting point; adapt it to the user's specific project.

---

## Workflow

### 1. Gather project info

Before generating anything, confirm with the user:

- **Report type**: PFE (Ingénieur), SFE (Licence), PFA, stage ouvrier, memoir
- **Language**: English or French (the template supports both; ISI guide is in French but English reports are accepted for IT projects)
- **Title** of the project
- **Author name(s)**
- **Academic supervisor** (encadrant académique) name
- **Company supervisor** (encadrant professionnel) name and company
- **Academic year** (e.g., 2025–2026)
- **Number of chapters** (typically 4–5 for PFE)
- **Chapter titles** if already known

If the user has already provided most of this, don't ask again — fill in what you have and note assumptions.

### 2. Generate the LaTeX project

Produce a **single-folder Overleaf-ready project** with this structure:

```
rapport/
├── main.tex              # Root document, compiles everything
├── preamble.tex          # All packages, settings, custom commands
├── frontmatter/
│   ├── cover.tex         # Cover page (page de garde)
│   ├── signatures.tex    # Signatures page
│   ├── dedications.tex   # Dedications (optional)
│   ├── acknowledgments.tex
│   └── abstracts.tex     # Résumés (AR, FR, EN) — goes on back cover
├── chapters/
│   ├── introduction.tex  # Introduction Générale
│   ├── chapter1.tex
│   ├── chapter2.tex
│   ├── chapter3.tex      # ... as many as needed
│   └── conclusion.tex    # Conclusion Générale
├── backmatter/
│   ├── bibliography.bib  # BibTeX file
│   └── appendices.tex    # Annexes
├── figures/               # Folder for images
│   └── .gitkeep
└── logos/                 # ISI and university logos
    └── .gitkeep
```

### 3. Formatting rules (summary — see references/isi-guide-specs.md for full detail)

**Paper & Print**: A4, recto only, hot-bound (reliure à chaud)

**Body text**: Times New Roman 12pt, 1.5 line spacing, justified. In LaTeX use `mathptmx` or `newtxtext`+`newtxmath` for Times.

**Title hierarchy** (use `titlesec` package):
| Level | LaTeX command | Font   | Size | Style |
|-------|--------------|--------|------|-------|
| 1     | `\chapter`   | Arial (helvet) | 14pt | Bold  |
| 2     | `\section`   | Arial  | 13pt | Bold  |
| 3     | `\subsection`| Arial  | 12pt | Bold  |

**Margins**: Top 2cm, Bottom 2cm, Right 2cm, Left 2.5–3cm (extra for binding). Header/footer at 1.5cm from edge.

**Pagination**: Arabic numerals, bottom-right. Starts at 1 on Introduction Générale. Front matter pages (dedications, acknowledgments, ToC) have no visible page number. Continuous numbering through appendices.

**Figures**: Caption below, centered. Format: `Figure X.Y: Caption text` (X = chapter, Y = sequential).

**Tables**: Caption above, left-aligned. Format: `Tableau X.Y: Caption text`.

**Citations**: Numbered in brackets `[1]`, `[2]` in order of appearance. Use `\cite{}` with `unsrt` or a numeric style. ISI recommends APA, Chicago, or ISO-690 — for bracket-style, `unsrt` or `IEEEtran` works well.

**Bibliography**: Use BibTeX/BibLaTeX. No separate webography needed.

**Target length**: ~60 pages (can exceed based on project scope).

### 4. LaTeX-specific implementation notes

**Packages to always include** (in `preamble.tex`):

```latex
% --- Encoding & Language ---
\usepackage[utf8]{inputenc}
\usepackage[T1]{fontenc}
\usepackage[english]{babel}        % or [french]{babel} for French reports

% --- Fonts: Times body + Helvetica (Arial substitute) titles ---
\usepackage{newtxtext,newtxmath}   % Times New Roman equivalent
\usepackage{helvet}                % Helvetica (closest to Arial in LaTeX)

% --- Page layout ---
\usepackage[a4paper, top=2cm, bottom=2cm, left=3cm, right=2cm,
            headheight=1.5cm, footskip=1.5cm]{geometry}

% --- Spacing ---
\usepackage{setspace}
\onehalfspacing                    % 1.5 line spacing

% --- Headers & footers ---
\usepackage{fancyhdr}

% --- Title formatting ---
\usepackage{titlesec}

% --- Figures & tables ---
\usepackage{graphicx}
\usepackage{caption}
\usepackage[list=true]{subcaption}
\usepackage{float}
\usepackage{array, booktabs, tabularx}

% --- Table of contents ---
\usepackage{tocloft}
\usepackage[hidelinks]{hyperref}

% --- Bibliography ---
\usepackage{cite}                  % for numeric [1,2,3] style

% --- Code listings (IT project) ---
\usepackage{listings}
\usepackage{xcolor}

% --- Misc ---
\usepackage{enumitem}
\usepackage{amsmath, amssymb}
\usepackage{appendix}
\usepackage{pdfpages}              % for including PDF pages if needed
```

**Title formatting with `titlesec`**:

```latex
% Chapter title: Arial 14pt bold
\titleformat{\chapter}[display]
  {\normalfont\fontsize{14}{17}\bfseries\sffamily}
  {\chaptertitlename\ \thechapter}{12pt}
  {\fontsize{14}{17}\bfseries\sffamily}
\titlespacing*{\chapter}{0pt}{-20pt}{20pt}

% Section: Arial 13pt bold
\titleformat{\section}
  {\normalfont\fontsize{13}{16}\bfseries\sffamily}
  {\thesection}{1em}{}

% Subsection: Arial 12pt bold
\titleformat{\subsection}
  {\normalfont\fontsize{12}{15}\bfseries\sffamily}
  {\thesubsection}{1em}{}
```

**Page numbering setup**:

```latex
% In main.tex, before front matter:
\pagenumbering{gobble}  % No page numbers on cover, dedications, etc.

% Right before \chapter{Introduction Générale} or first chapter:
\pagenumbering{arabic}
\setcounter{page}{1}

% Footer with page number bottom-right:
\pagestyle{fancy}
\fancyhf{}
\fancyfoot[R]{\thepage}
\renewcommand{\headrulewidth}{0pt}
```

**Figure and table captions**:

```latex
% Figures: caption below, centered
\captionsetup[figure]{position=below, justification=centering,
               labelfont=bf, font=small, labelsep=colon}

% Tables: caption above, left-aligned
\captionsetup[table]{position=above, justification=raggedright,
               singlelinecheck=false, labelfont=bf, font=small, labelsep=colon}
```

**Numbering format** — figures and tables by chapter:

```latex
\counterwithin{figure}{chapter}
\counterwithin{table}{chapter}
```

### 5. Content guidance

When the user asks you to help write content for sections, follow these principles from the ISI guide:

**Introduction Générale** (1–3 pages):
- Present the project context (domain: security, telecom, AI, etc.)
- Briefly introduce the host company
- State project objectives and the problem being solved
- Mention tools and methods chosen (and why)
- Announce the report plan (use future tense, write in prose — no bullet lists)
- Use "we" (nous de modestie / editorial "we")

**Each Chapter**:
- Starts with a partial introduction announcing what the chapter covers
- Ends with a partial conclusion summarizing the chapter and transitioning to the next
- Cite sources with `\cite{key}` — renders as `[N]`
- Justify every technology/tool choice by comparing alternatives
- Distinguish personal contributions from existing work
- Never complain about difficulties — an engineer solves problems
- Avoid superlatifs and marketing language for tools

**Conclusion Générale** (≤1 page):
- Brief summary of the work
- Recall objectives from the introduction
- Professional assessment: what was achieved, what wasn't
- Personal takeaways
- Limitations and future perspectives

**Abstracts** (back cover, 4ème de couverture):
- Three versions: Arabic, French, English
- Each with ~5 keywords
- No machine-translation copy-paste — use tools like DeepL then rephrase

### 6. Anti-plagiarism reminder

Always remind the user: ISI uses electronic plagiarism detection. Every borrowed idea must be cited. Direct quotes must be in quotation marks with a source. Translating text without citing the original is plagiarism. Penalties include report rejection or university expulsion.

### 7. Delivering the output

- Create all `.tex` files in the working directory
- Organize them in the folder structure above
- Zip the entire `rapport/` folder
- Copy the zip to `/mnt/user-data/outputs/`
- Present the file to the user with instructions to upload to Overleaf

If the user only needs specific parts (e.g., "just the preamble" or "help me write chapter 3"), generate only what's requested while still following all formatting norms.

---

## Common pitfalls to avoid

1. **Don't use `\underline` or `\textbf` in body text** — the guide prohibits underlining and excessive bold. Bold is only for titles.
2. **Don't use Roman numerals** for section numbering — Arabic only.
3. **Don't skip numbering levels** — if you have 2.1, you must have 2.2 before 2.3. No orphan sections (e.g., 2.1 alone without 2.2).
4. **Don't reference figures as "the figure below"** — use `Figure~\ref{fig:label}` with expressions like "as shown in Figure 3.1".
5. **Don't put dedications/acknowledgments/ToC in the table of contents** — they are front matter and excluded.
6. **Don't forget**: the cover page is printed on thick colored cardstock, followed by a blank page, then an identical internal title page on normal paper.
7. **Don't use `etc...`** — either use `etc.` or `...` but never both together.
8. **French typography** (if report is in French): thin space before `;`, `:`, `!`, `?`. Use `\og` and `\fg` for guillemets. The `babel` package with `french` handles most of this.
