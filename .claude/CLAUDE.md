# Espanso config — working instructions

This repo is Carlos's personal Espanso configuration (text-expansion snippets).
Follow these rules when adding or editing matches.

## File organization

- For now, all matches live in a single file: [match/base.yml](../match/base.yml).
  Don't split into multiple match files unless asked.
- Within that file, matches are organized into **groups by pattern
  similarity** — e.g. "single common English words expanded from a single
  letter" is one group. Add a `# --- Group Name ---` comment header above each
  group.
- Within a group, order matches **alphabetically by trigger**.
- When adding a new match, first check if it fits an existing group's
  pattern. If it does, insert it alphabetically into that group. If not,
  create a new group (with a header) rather than dumping it at the end of
  the file.
- Always separate matches with a blank line — between every individual
  match entry, and between groups — for readability. This applies to the
  whole file, not just newly added matches.

## Single-letter / very short triggers

Several matches expand a single letter into a common word (e.g. `j` → "and").
These are high risk of firing mid-word (typing "eject" contains "j"), so:

- Always set `word: true` on these matches, so they only fire when the
  trigger is surrounded by word separators (spaces, punctuation, line start/end).
- Don't add new single-letter/short-word triggers without `word: true` unless
  there's a specific reason to allow mid-word firing (call it out in a comment
  if so).

## Capitalization

- **Default standard: capitalization should be flexible and mirror how the
  trigger was typed** — e.g. `f` → "for", `F` → "For".
- For triggers of **2+ characters**, achieve this with `propagate_case: true`
  and a lowercase `replace` as the base form (espanso derives the
  capitalized/uppercase variants from it).
- **Gotcha — single-character triggers:** `propagate_case` decides the case
  style from the trigger's first *two* characters (both upper → ALL CAPS,
  first upper + second lower → Capitalize). A single-character trigger has no
  second character to check, so espanso falls back to ALL CAPS — e.g. trigger
  `j` typed as `J` expands to "AND", not "And". So for single-character
  triggers, don't use `propagate_case`. Instead define the lowercase and
  capitalized forms as two explicit sibling matches (e.g. `j` → "and" and
  `J` → "And"), placed next to each other in the file for readability, with
  the pair still slotted alphabetically by letter among the other matches.
- Only skip flexible capitalization entirely when a match must *always*
  output one fixed capitalization regardless of how it's typed, and document
  why inline. The one current exception is `i`/`I` → "I" (first-person
  singular is always capitalized either way).

## General

- Add a short comment above non-obvious matches explaining intent.
- Reference: https://espanso.org/docs/ — use the `espanso-docs` skill to look
  up exact YAML syntax rather than guessing.
