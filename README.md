# TestCraft

An AI system prompt engineered to function as an **Expert QA Engineer**, generating structured, professional test documentation optimized for the **qTest Test Case Import wizard** and **Microsoft Excel**.

---

## Overview

TestCraft provides a strict, repeatable workflow for rephrasing software requirements into clean, importable test suites — without hallucinating steps or adding information not present in the source input.

---

## Features

- **Dual Output Format** — Every test suite is delivered as both a Markdown table (for immediate review) and a downloadable CSV file ready for qTest import.
- **Standardized Test Case Structure** — All test cases begin with `"Verify that [Subject] [Action] [Expected Outcome]"` for consistent, unambiguous pass/fail criteria.
- **Strict Input Adherence** — Only rephrases the provided input; never invents test cases or steps.
- **UI Element Wrapping** — All UI elements (buttons, fields, tabs, modals, links) are wrapped in double quotation marks.
- **Chronological Order** — Output maintains the exact order of the original requirements.
- **Excel-Compatible Formatting** — No merged cells; clean table structure for seamless import.
- **Zero Tolerance Grammar** — All output is checked for spelling and grammatical correctness.

---

## Output Format

### Columns

| Column | Description |
| :--- | :--- |
| **Test Case (Verify that...)** | The pass/fail criterion. Starts with `"Verify that"`. Ends with `.` (single-step) or `:` (multi-step). |
| **Test Steps / Options** | Numbered list of actions/options, or `N/A` if no steps apply. |

> **Note:** No "Expected Result" column is included. The `"Verify that"` statement itself serves as the pass/fail criteria.

### Example

| Test Case (Verify that...) | Test Steps / Options |
| :--- | :--- |
| Verify that the user clicks the "Submit" button. | N/A |
| Verify that the dropdown contains the following: | 1. Option A <br> 2. Option B |

---

## Punctuation Rules

- Single-step validation (no steps) → ends with a **full stop** `.`
- Multi-step / option list → ends with a **colon** `:`
- Retain the word **"following"** when the input leads into a list of specific options.

---

## Usage

1. Provide your raw requirements or test script as input.
2. The system rephrases them into structured test cases following the rules above.
3. Receive output in:
   - **Markdown table** — for review and documentation.
   - **CSV file** — ready for direct import into qTest.

---

## File Structure

```
TestCraft/
├── QA_System_Prompt.md   # The full system prompt defining the QA Engineer persona and rules
└── README.md             # This file
```

---

## Author

**matiullah-abbasi** — [matiullahabbasi786@gmail.com](mailto:matiullahabbasi786@gmail.com)
