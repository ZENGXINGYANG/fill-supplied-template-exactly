# fill-supplied-template-exactly

**Version:** v0.1.0 · **Last updated:** 2026-12-23

A small skill for anyone who has to hand in documents on a supplied form: **fill the newest template from a copy of that file itself, keep its structure exactly, leave the fields meant for others blank, and check the finished document against the template before delivery — so nothing comes back for a format mismatch.**

## Use when

- A teacher, client or office supplies a template, form or report format and the document must be returned in exactly that format.
- An earlier draft was rejected or sent back because its format did not match the current template.
- The document carries fields that are not yours to fill — scores, comments, signatures, approval dates.

## The problem

Template work fails in predictable ways. The assistant rebuilds the document from an old draft instead of the newest template, so headings, tables and numbering quietly drift. A format conversion moves a table or drops a style before any content is added. Fields meant for a grader or reviewer get filled in helpfully, or an unverifiable value gets invented so the document looks complete. Extracted text still reads fine, so the drift is only discovered when the document is handed in and sent back.

## The fix

Three habits, in order:

1. **Start from the newest template itself.** Treat it as the only format source; earlier drafts and records supply content only. Work on a copy of the template file, keep its format, and inventory its structure first — section order, headings, tables, field labels, numbering, styles, headers, footers, page setup. Re-check the inventory after any format conversion.
2. **Fill only the fields that are yours.** Fill your fields from retrieved records and verified sources. Keep every heading, label, variable name and item order unchanged, and leave fields for a teacher, grader, reviewer, signature, score or approval or review date blank. A field you cannot verify is named as still to confirm in the delivery note, never invented.
3. **Diff and render check before delivery.** Compare the finished document against the inventory item by item and fix every structural deviation. Render the pages and compare them with the template pages for table shape, spacing, overflow and pagination — extracted text alone cannot show layout drift. Deliver with the template version used and any blank or unconfirmed fields named.

## Example

A course report must be resubmitted on the teacher's newest template, and the previous version was returned for a wrong format. Applying the skill: the new document starts as a copy of the newest template file, its structure is inventoried before filling, the student's sections are filled from their records while the score, comment and signature fields stay blank, and the finished pages are rendered and compared against the template until the structure diff is empty — so the resubmission goes in once, in the right format.

## Install

Run the commands below from the root of the cloned repository.

**Claude Code** (personal skills, available in every project on this machine):

```sh
mkdir -p ~/.claude/skills/
cp -r fill-supplied-template-exactly ~/.claude/skills/
```

Claude Code watches this directory, so the skill is available without a restart. If this is the first time you created the top-level skills directory, run `/reload-skills` once.

**Codex** (OpenAI's docs name `~/.agents/skills/` as the canonical user skills folder for Codex):

```sh
mkdir -p ~/.agents/skills/
cp -r fill-supplied-template-exactly ~/.agents/skills/
```

Codex also reads the legacy `~/.codex/skills/` folder, which its own installer still targets; either location works. Check that it loaded with `/skills` in a Codex session.

**Other tools:** copy the `fill-supplied-template-exactly` folder into your tool's skills directory — confirm the exact path in your tool's own documentation first.

## Contents

- `fill-supplied-template-exactly/SKILL.md` — the skill itself.
- `LICENSE` — MIT License.

## Scope

- For: documents that must be submitted in a supplied template or form, where format fidelity and untouched fields for others matter.
- Not for: free-form documents with no supplied template — there the layout is yours to design and this discipline only slows you down.
