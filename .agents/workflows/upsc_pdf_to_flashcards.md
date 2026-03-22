---
description: Processing UPSC PDFs into Obsidian spaced-repetition flashcards
---

# Workflow: UPSC PDF to Obsidian Flashcards

This workflow describes the process the AI Assistant follows to convert UPSC material (like History PDFs) into active-recall notes and flashcards for Obsidian's Spaced Repetition plugin.

## 1. Extract Text from PDF
**Command / Tool:** `run_command` with `pdftotext` or a Python script using `pypdf`/`PyMuPDF`.
- Choose the relevant chapter or page sequence to prevent context exhaustion.
- Extract the raw text.

## 2. Structure the Content
Analyze the raw text and break it down into:
- **Core Narrative:** High-level summary of the "Why" and "How".
- **Chronology / Sequences:** A timeline list of events.
- **Factual Data:** Names, locations, and specific impact.

## 3. Generate Markdown with Spaced Repetition Formatting
Create a `.md` file in the user's Obsidian vault (`/home/vijay/projects/UPSC/UPSC/`).

**Required Rules for Formatting:**
- **Tag:** Always include `#flashcards` (or a subdeck like `#flashcards/modern_history`) at the top of the file.
- **Single-line Flashcards (Direct Facts):**
  Format: `Question :: Answer`
- **Multi-line Flashcards (Comparisons or Sequences):**
  Format: 
  ```
  Question
  ?
  Answer Line 1
  Answer Line 2
  ```
- **Cloze Deletions (Fill in the blanks):**
  Format: `==highlighted text==`

## 4. Implement Strategic Learning Traps
- **Chronology Traps:** Use Sequence questions (Multi-line) to arrange events in order.
- **Familiarity Traps (Mock Tests issues):** Create "Close-Call" multi-line flashcards that explicitly compare confusing entities (e.g., Ryotwari vs. Mahalwari).
- **Name Confusions:** Use cloze deletions deeply tied to the narrative impact. Include `[[Topic]]` wikilinks.

## 5. Review with User
- Complete the `.md` generation and ask the user to review the cards in Obsidian.
