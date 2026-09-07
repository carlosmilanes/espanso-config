# Espanso config — working instructions

This repo is Carlos's personal Espanso configuration (text-expansion snippets).
Follow these rules when adding or editing matches.

## File organization

- Matches are split across two files, both auto-loaded and merged by
  espanso:
  - [match/base.yml](../match/base.yml) — the personal set (the default;
    new matches go here unless they're work-specific).
  - [match/work.yml](../match/work.yml) — work-only vocabulary, kept
    separate so it can be disabled in bulk or excluded when sharing the
    config. Put a new match here only when it's work-specific.
  Don't create further match files unless asked.
- Within each file, matches are organized into **groups by pattern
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
- **Gotcha — triggers with only one actual letter:** `propagate_case` decides
  the case style from the trigger's first *two* characters (both upper → ALL
  CAPS, first upper + second lower → Capitalize). A trigger with only one
  actual letter has no second letter to check, so espanso falls back to ALL
  CAPS. This hits plain single-character triggers (`j` typed as `J` expands
  to "AND", not "And") *and* punctuation-prefixed single-letter triggers
  like the `;`-prefixed group (`;w` typed as `;W` would expand to "WHAT", not
  "What") — the leading punctuation doesn't count as a letter either. So for
  any trigger with only one real letter, don't use `propagate_case`. Instead
  define the lowercase and capitalized forms as two explicit sibling matches
  (e.g. `j` → "and" and `J` → "And"; `;w` → "what" and `;W` → "What"), placed
  next to each other in the file for readability, with the pair still
  slotted alphabetically among the other matches.
- Only skip flexible capitalization entirely when a match must *always*
  output one fixed capitalization regardless of how it's typed, and document
  why inline. The one current exception is `i`/`I` → "I" (first-person
  singular is always capitalized either way).

## Plural nouns

- When adding a shorthand match for a noun that has a common plural, also add
  the plural as its own sibling match: take the singular trigger and append
  `s`, with `replace` set to the plural word (e.g. `qn` → "question" and
  `qns` → "questions"; `th` → "thing" and `ths` → "things"). Alphabetical
  ordering already places the `s`-suffixed trigger right after its singular,
  so no special placement is needed.
- Only skip the plural sibling when the word doesn't pluralize normally, or a
  plural form isn't a natural fit (e.g. mass nouns) — no need to force it.

## Verb 3rd-person conjugation

- Same idea as plural nouns: when adding a shorthand match for a verb, also
  add its 3rd-person-singular ("he/she/it") form as a sibling match, by
  appending `s` to the base trigger (e.g. `st` → "start" and `sts` →
  "starts"; `bg` → "begin" and `bgs` → "begins"). Alphabetical ordering
  already places it right after the base form.
- Skip it for verbs whose 3rd-person form isn't a plain `+s` (e.g. "have" →
  "has", "be" → "is" — those are already covered by their own dedicated
  matches) or where it wouldn't be a natural fit.

## Newlines in a replacement

- A `replace` containing `\n` injects by default as a simulated Enter
  keypress, which can trigger unwanted side effects in the target app (e.g.
  submitting a chat message instead of just adding a line break).
- If a match needs a literal newline without that side effect, add
  `force_mode: clipboard` to that match. This overrides the injection
  backend for just that one match (pasting the text instead of simulating
  keystrokes), leaving every other match on the default backend. See the
  `;lkj` match in `match/base.yml` for an example.

## General

- Add a short comment above non-obvious matches explaining intent.
- Reference: https://espanso.org/docs/ — use the `espanso-docs` skill to look
  up exact YAML syntax rather than guessing.
