---
name: espanso-docs
description: Look up official Espanso documentation efficiently while working on this user's Espanso config (match files under match/, config/default.yml, triggers, replacements, forms, scripting/shell extensions, packages, regex triggers, variables, troubleshooting). Use this whenever the task touches Espanso — editing YAML match files, adding a new snippet/trigger, debugging why a match isn't firing, configuring app-specific behavior, installing or building a package, or anything referencing espanso.org — even if the user doesn't say "documentation" explicitly. Fetch only the specific doc page relevant to the task rather than guessing at syntax from memory.
---

# Espanso docs lookup

Espanso's docs (https://espanso.org/docs/) are the ground truth for match-file
syntax, config options, and extension behavior — don't guess at YAML keys or
CLI flags from memory or from older Espanso versions' conventions. Fetch the
relevant page with WebFetch before writing or debugging config.

## How to use this

1. Check the **gotchas section below first** — anything noted there is
   specific to this user's setup and overrides the general docs.
2. Identify which doc section covers the task from the map below and fetch
   *that page only* — don't pull the whole site into context. Most tasks need
   exactly one page.
3. If a fetched page links deeper into something relevant (e.g. Basics links
   to a specific Extension type), follow that specific link rather than
   re-fetching the parent section.
4. After fetching, apply what you learned to this repo's actual files
   (`config/default.yml`, `match/*.yml`) — those are ground truth for what's
   *currently configured*, docs are ground truth for what's *possible*.

## Doc section map

| Task | URL |
|---|---|
| Installing / first-time setup | https://espanso.org/docs/get-started/ |
| Match file basics (trigger/replace syntax, YAML structure) | https://espanso.org/docs/matches/basics/ |
| Extensions (date, clipboard, shell, random, echo, etc.) | https://espanso.org/docs/matches/extensions/ |
| Organizing matches across multiple files/groups | https://espanso.org/docs/matches/organizing-matches/ |
| Forms (interactive input dialogs) | https://espanso.org/docs/matches/forms/ |
| Regex triggers | https://espanso.org/docs/matches/regex-triggers/ |
| Variables (nesting, params, global vars) | https://espanso.org/docs/matches/variables/ |
| Quotes / apostrophe handling | https://espanso.org/docs/matches/quotes/ |
| Real-world match examples | https://espanso.org/docs/matches/examples/ |
| Config basics (config/default.yml structure) | https://espanso.org/docs/configuration/basics/ |
| App-specific configs (different behavior per app) | https://espanso.org/docs/configuration/app-specific-configurations/ |
| Include/exclude rules | https://espanso.org/docs/configuration/include-and-exclude/ |
| Full config options reference | https://espanso.org/docs/configuration/options/ |
| Packages (installing, structure) | https://espanso.org/docs/packages/basics/ |
| Packages Hub (browsing available packages) | https://hub.espanso.org |
| Sync across machines | https://espanso.org/docs/sync/ |
| Troubleshooting (incl. macOS Secure Input) | https://espanso.org/docs/troubleshooting/secure-input/ |
| CLI basics | https://espanso.org/docs/command%20line/cli/ |
| CLI command reference | https://espanso.org/docs/command%20line/cli_list/ |
| Security model | https://espanso.org/docs/security/ |
| Community tools/plugins | https://espanso.org/docs/tools/ |

Note: the CLI URLs contain a literal space (`command line`), url-encoded above
as `%20` — pass it through as-is if WebFetch balks at the raw space.

If a task doesn't map cleanly to one row (e.g. "why isn't my trigger firing
in app X"), start from Troubleshooting or App-specific configurations, not
the general index.

## Gotchas / version notes

*(Empty so far — append findings here as we hit them, e.g. version-specific
quirks, macOS-specific permission issues, or places where this user's actual
behavior diverged from what the docs describe. Include the Espanso version
and OS when it's version-dependent.)*
