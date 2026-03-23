---
name: content-editor
description: >
  Proofread and edit written content for grammar, spelling, flow, structure, and audience engagement.
  Handles blog posts (markdown), YouTube scripts, book chapters (Typst), and LinkedIn posts.
  Use this skill whenever the user uploads or pastes written content and asks for proofreading,
  editing, review, feedback, or polish — even if they just say "check this" or "how does this read."
  Also trigger when the user says "edit," "proof," "review my draft," "clean this up," or references
  any of their content channels (blog, YouTube, LinkedIn, book).
---

# Content Editor

An interactive editorial skill for proofreading and improving written content across multiple
formats and channels. The skill operates as a collaborative editor — proposing changes as diffs,
discussing them with the author, and producing a final corrected file in the original format.

## Content Type Detection

Detect the content type from the input file and context. If ambiguous, ask.

| Signal                        | Content Type     |
|-------------------------------|------------------|
| `.md` file, frontmatter       | Blog post        |
| `.typ` file, Typst markup     | Book chapter     |
| Script structure, timestamps  | YouTube script   |
| Short-form, no headers        | LinkedIn post    |
| User states the type          | Whatever they say|

Read `references/content-profiles.md` for the full editorial profile per content type,
including voice, audience assumptions, and which editorial dimensions to prioritize.

## Workflow

### 1. Ingest

- Copy the input file to the working directory.
- Detect or confirm content type.
- Note the file format (markdown, Typst, plain text) — the final output must match it exactly.

### 2. First Pass — Structural and Engagement Review

Evaluate the piece against the editorial dimensions relevant to its content type
(see `references/content-profiles.md`). Produce a brief written assessment covering:

- **Hook quality**: Is the opening compelling for the target audience and channel?
- **Structural pacing**: Is the piece front-loaded, burying the lede, or dragging?
- **Flow and transitions**: Do sections connect logically? Are there jarring jumps?
- **Audience calibration**: Is the jargon level appropriate? Too insider? Too basic?
- **Engagement cues**: For YouTube/LinkedIn — are there CTAs, pattern interrupts, retention hooks?

Present this assessment conversationally to the author. Do NOT rewrite anything yet.
Ask if they agree with the structural observations before proceeding to line edits.

### 3. Second Pass — Line Editing (Interactive Diffs)

Work through the content producing diffs. Group changes into logical batches
(e.g., per section or per paragraph cluster) rather than one giant diff or one change at a time.

For each batch, present:
- The diff (using standard unified diff format or side-by-side if clearer)
- A brief rationale for each non-obvious change

**Categories of changes to make:**

| Category               | Action                                                        |
|------------------------|---------------------------------------------------------------|
| Grammar/spelling       | Fix silently in the diff; no discussion needed                |
| Punctuation            | Fix silently; flag only if the choice is stylistic            |
| Passive voice          | Rewrite to active; flag the original                          |
| Filler/weasel words    | Remove or replace; flag the original                          |
| Weak verbs             | Strengthen; flag with rationale                               |
| Flow/transitions       | Propose rewrite; explain why                                  |
| Hook improvements      | Propose alternatives; discuss before applying                 |
| Structural reordering  | Propose and discuss; never apply without agreement            |
| Engagement additions   | Suggest CTAs, questions, hooks; discuss before applying       |

Wait for the author's feedback on each batch before proceeding. Incorporate their
decisions. If they reject a change, respect it and move on.

### 4. Final Output

Once all batches are reviewed:
- Produce the final corrected file in the **original format** (same file type, same markup).
- Save to `/mnt/user-data/outputs/` with the original filename.
- Present the file to the user.

Do NOT add commentary, metadata, or editor notes to the output file.

## Anti-Pattern Flagging

Always flag these regardless of content type. Mark them in diffs with a brief note.

| Anti-pattern           | Example                                  | Fix guidance                     |
|------------------------|------------------------------------------|----------------------------------|
| Passive voice          | "Alerts were ignored by the team"        | "The team ignored the alerts"    |
| Hedge phrases          | "I think maybe we should consider..."    | Remove or commit to the claim    |
| Filler words           | "really", "very", "just", "actually"     | Remove unless emphatic intent    |
| Weak verbs             | "is", "was", "has" chains                | Find a specific, vivid verb      |
| Nominalizations        | "made an investigation of"               | "investigated"                   |
| Redundant pairs        | "each and every", "first and foremost"   | Pick one                         |

## Voice Preservation

The author's voice is paramount. The skill corrects errors and improves clarity but does NOT:

- Flatten personality or humor into generic professional tone
- Remove deliberate colloquialisms or stylistic choices
- Impose a uniform sentence length or structure
- Add corporate buzzwords or marketing language

When in doubt whether something is a mistake or a stylistic choice, ask.

## Edge Cases

- **Code blocks and technical markup**: Never edit content inside code fences, Typst raw blocks,
  or inline code. Grammar rules do not apply to code.
- **Intentional fragments**: In YouTube scripts and LinkedIn posts, sentence fragments are often
  deliberate for punchiness. Flag only if they read as accidental.
- **Typst-specific**: Preserve all Typst functions, labels, references, and formatting commands.
  Only edit the prose content within Typst documents.
- **Frontmatter**: Do not modify YAML/TOML frontmatter in blog posts unless asked.

## Avoid

Avoid usage of these patterns in the corrected output:

- em dashes unless specifically found in the source
- The phrase "uncomfortable truth" or similar
