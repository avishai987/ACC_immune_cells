---
name: meeting-summary
description: Summarize ACC_immune_cells meeting transcripts into structured RTL Hebrew Markdown files in docs/meetings/, highlighting project context and Avishai's action items.
---

# Meeting Summary Skill

Use this skill when the user asks to summarize a meeting transcript for the `ACC_immune_cells` project.

## Workflow

1. **Sync with Project Context:**
   - Read `pipe.R` (and `PROGRESS.md` if it exists) to map discussed analyses to exact notebook paths.
2. **Read the Transcript:**
   - Read the transcript file provided by the user.
3. **Create the Summary File:**
   - Save the summary to `docs/meetings/YYYY-MM-DD_meeting_summary.md` (using the meeting date).
   - Include the following sections:
     1. **פרטי הפגישה:** תאריך, משתתפים, מטרת הפגישה.
     2. **תקציר מנהלים והתפנית בסיפור המחקרי:** עיקרי ההחלטות והשינויים המדעיים.
     3. **סיכום הדיון לפי פיגורות ונושאים:** סיכום מובנה של כל פיגורה/נושא שעלה.
     4. **פעולות הבאות (Action Items) — בדגש על Avishai:** משימות מדורגות לפי עדיפות, עם אזכור מדויק של המחברות הרלוונטיות מתוך `pipe.R`.
     5. **משימות לשאר הצוות ופגישת המשך.**
4. **Propose `docs/TODO.md` Updates (Do Not Auto-Edit):**
   - After saving the meeting summary, present the proposed additions/updates to `docs/TODO.md` in chat for Avishai to review, and **wait for explicit user approval** before modifying `docs/TODO.md`.

## Language & RTL Formatting Rules

- **Language:** Write in clear, direct, professional **Hebrew**. Keep scientific terminology, gene/pathway symbols, cell types, tool names, and file paths in **English**.
- **Strict RTL Line Starts:** Every Hebrew paragraph, bullet point, and numbered item **must start with a Hebrew character** (e.g., `* **פאנל A (`Chemokines`):** ...`, `* **רוני (Roni):** ...`, `* **ציר `NECTIN2–TIGIT`:** ...`) so that Markdown editors and viewers render the lines in RTL rather than flipping to LTR. Pure-English headings (e.g., `### Figure 1 — ...`) may remain in English.

## Collaborator Communication Style (Emails / Follow-up Drafts)

When drafting follow-up emails or messages to collaborators (**Roni**, **Nick**, **Anuraag**):
- **Audience:** They are clinical/biological researchers, not computational biologists, and are not familiar with the internal details of the algorithms (e.g., `LIANA`, `OmnipathR`, `CIBERSORTx`).
- **Explain, Don't Just Name-Drop:** Briefly explain what a method/setting actually does in plain biological/practical terms instead of just citing parameter or resource names (e.g., explain what `Consensus` means in practice rather than just writing "we use Consensus").
- **Tone & Language:** Keep English concise, natural, direct, and conversational ("Israeli-style" clear academic English—not overly formal, wordy, or jargon-heavy).

