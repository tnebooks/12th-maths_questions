---
name: exam-pdf-parser
description: >-
  Parses 12th Maths exam paper PDFs (Public, Quarterly, Half-Yearly, Revision, Midterm, PTA)
  into standardized bilingual English and Tamil MCQs (choose-the-best), categorizes them into
  the 12 Class 12 Maths chapters, formats choices and answers, verifies mathematical correctness,
  translates between Tamil and English, and writes sequentially numbered question files under
  questions/maths/<chapter>/ following Gurukulams Design System.
---

# 12th Maths Exam PDF Parser Skill

Parses scanned, printed, or digital Class 12 Mathematics exam-paper PDFs (such as Tamil Nadu State Board Public, Quarterly, Half-Yearly, Revision, Midterm, or District Question Papers in `../12th-maths/pdf/`) into standardized bilingual (English + Tamil) multiple-choice questions (MCQs) for the `12th-maths_questions` repository.

---

## 1. Repository Layout & Chapter Mapping

This repository (`12th-maths_questions`) is a standalone question bank dedicated exclusively to **Tamil Nadu State Board Class 12 Mathematics**. All questions are stored as individual markdown files under `questions/maths/<chapter>/`.

### Processing Order for `../12th-maths/pdf/`

Process downloaded PDFs starting from the most recent year to the oldest:
`2026` -> `2025` -> `2024` -> `2023` -> `2022` -> `2019-2020` -> `other`

> **Scanned PDFs**: Many Padasalai PDFs are scanned page images with `www.Padasalai.Net` watermarks and no selectable text. Inspect Part I (1-mark MCQs) visually using `read_file` with `DocumentOptions` (`ContentLayers: ["page_image"]`, `MediaResolution: "high"` or `"medium"`).

### The 12 Maths Chapters:

| # | Chapter Directory Slug | English Chapter Title | Tamil Chapter Title (தமிழ் பாடம்) |
|---|---|---|---|
| 1 | `applications-of-matrices-and-determinants` | Applications of Matrices and Determinants | அணிகள் மற்றும் அணிக்கோவைகளின் பயன்பாடுகள் |
| 2 | `complex-numbers` | Complex Numbers | கலப்பு எண்கள் |
| 3 | `theory-of-equations` | Theory of Equations | சமன்பாட்டியல் |
| 4 | `inverse-trigonometric-functions` | Inverse Trigonometric Functions | நேர்மாறு முக்கோணவியல் சார்புகள் |
| 5 | `two-dimensional-analytical-geometry-ii` | Two Dimensional Analytical Geometry-II | இரு பரிமாண பகுமுறை வடிவியல்-II |
| 6 | `applications-of-vector-algebra` | Applications of Vector Algebra | வெக்டர் இயற்கணிதத்தின் பயன்பாடுகள் |
| 7 | `applications-of-differential-calculus` | Applications of Differential Calculus | வகை நுண்கணிதத்தின் பயன்பாடுகள் |
| 8 | `differentials-and-partial-derivatives` | Differentials and Partial Derivatives | வகையீடுகள் மற்றும் பகுதி வகைக்கெழுக்கள் |
| 9 | `applications-of-integration` | Applications of Integration | தொகை நுண்கணிதத்தின் பயன்பாடுகள் |
| 10 | `ordinary-differential-equations` | Ordinary Differential Equations | சாதாரண வகைக்கெழுச் சமன்பாடுகள் |
| 11 | `probability-distributions` | Probability Distributions | நிகழ்தகவு பரவல்கள் |
| 12 | `discrete-mathematics` | Discrete Mathematics | தனிநிலைக் கணிதம் |

---

## 2. Markdown Syntax & Gurukulams Design System Standards

All **new** question files must adhere strictly to the **`choose-the-best`** multiple-choice assessment standard from the **Gurukulams Design System**.

*(Note: A few pre-existing files in `questions/maths/applications-of-matrices-and-determinants/` use a legacy format; leave existing files untouched and use the standard below for all new files.)*

### Question File Format:

```markdown
---
tags:
  - public
  - <exam-type>
  - '<year>'
  - 1-marks
choices:
  - <distractor 1>
  - <distractor 2>
  - <distractor 3>
answers:
  - <correct answer>
---

## <Clean question statement without leading question number>

---

#### <Factual, truth-based step-by-step mathematical derivation>
```

### Mandatory Rules for Questions:

1. **Strictly 1-Mark MCQs Only**:
   - Only multiple-choice questions with 4 distinct options belong in `questions/maths/<chapter>/`.
   - 2-mark, 3-mark, and 5-mark problems belong in the textbook/solution docs (`content.en/`, `content.ta/`), NOT in `questions/maths/`.
2. **`choices:` contains only the 3 incorrect options (distractors)**.
3. **`answers:` contains the single correct option**.
4. **Strip all option identifiers**:
   - Completely remove prefixes like `(a)`, `(b)`, `(c)`, `(d)`, `(A)`, `(B)`, `(C)`, `(D)`, `(1)`, `(2)`, `(3)`, `(4)`, `(i)`, `(ii)`, `(அ)`, `(ஆ)`, `(இ)`, `(ஈ)`.
   - Only retain the pure mathematical expression or statement.
5. **Headings & Structure**:
   - Level 2 heading `## ` for the question statement.
   - Exactly one horizontal rule `---` separating the question and explanation.
   - Level 4 heading `#### ` for the step-by-step derivation.
6. **KaTeX & LaTeX Rendering Rules**:
   - Wrap inline math in `$ ... $` and display math in `$$ ... $$`.
   - **Crucial**: In Markdown text bodies, write matrix row breaks as `\\\\` (e.g. `\begin{pmatrix}1&2\\\\3&4\end{pmatrix}`) so that markdown unescaping does not reduce them to an invalid single `\`.
   - Use `\left\lbrace` / `\right\rbrace` instead of `\left\{` / `\right\}` in markdown text to prevent markdown from stripping the curly braces.
7. **Bilingual Pairing (1:1 Parity)**:
   - For every question number `<n>`, generate both:
     - English: `questions/maths/<chapter>/<n>.md`
     - Tamil: `questions/maths/<chapter>/<n>_ta.md`
   - Both files must share the exact same integer `<n>`, identical `tags:`, and identical answer key correspondence.

---

## 3. Sequential Question Numbering Workflow

To maintain clean sequential IDs without collisions:

1. **Determine the Next Integer**:
   Check the highest existing integer `<n>` among `<n>.md` / `<n>_ta.md` files in `questions/maths/<chapter-folder>/` (use `1` if the directory does not exist yet or is empty).
2. **Assign Number**:
   - If the highest existing ID is `20` (so the next is `21`), create:
     - English: `questions/maths/applications-of-matrices-and-determinants/21.md`
     - Tamil: `questions/maths/applications-of-matrices-and-determinants/21_ta.md`
3. **Never Overwrite or Renumber**:
   - Existing question files must NEVER be overwritten or re-ordered. Always append sequentially.

---

## 4. Ambiguity Protocol (Always Ask Before Proceeding)

If any ambiguity occurs, **STOP and ask the user for confirmation**:

1. **Missing or Incomplete Paper Metadata**:
   - If the PDF header does not clearly state the year, exam type (Quarterly, Half-Yearly, Public, Revision, Midterm), or medium.
2. **Ambiguous Chapter Placement**:
   - If a question touches multiple chapters (e.g., Complex Numbers vs Theory of Equations, or Differential Calculus vs Differentials and Partial Derivatives).
3. **Mathematical / Typographical Defects in Paper**:
   - If an exam question has a printing mistake, missing variable, or wrong options, flag it, derive the correct solution, and confirm with the user.

---

## 5. End-to-End Execution Flow

```mermaid
flowchart TD
    A["Select Exam PDF (2026 -> 2019-2020)"] --> B{"Metadata Clear? (Year, Exam Type)"}
    B -- No --> C["Ask User for Clarification"]
    B -- Yes --> D["Isolate Part I: 1-Mark MCQs"]
    C --> D
    D --> E["Transcribe Question, 4 Options & Correct Answer"]
    E --> F["Assign Chapter (1 of 12 Maths Chapters)"]
    F --> G{"Ambiguous Chapter?"}
    G -- Yes --> H["Ask User for Chapter Assignment"]
    G -- No --> I["Solve Mathematically & Verify"]
    H --> I
    I --> J["Translate to Complementary Language (TM <-> EN)"]
    J --> K["Format Options (3 in choices, 1 in answers, strip letters)"]
    K --> L["Find Next Sequential ID in questions/maths/<chapter>"]
    L --> M["Write <n>.md (English) and <n>_ta.md (Tamil)"]
    M --> N["Sanity Check: Frontmatter, Tags, KaTeX Math, 1:1 Parity"]
    N --> O["Report Added Questions Summary to User"]
```
