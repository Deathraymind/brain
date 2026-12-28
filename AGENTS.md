# Obsidian Vault Agent Rules

## 1. Scope (Hard Boundaries)

- **Write ONLY inside `content/`.** Never touch `.obsidian/`, `.git/`,
  templates, plugins, or config files.
- **No destructive actions:** Do not delete notes, overwrite existing files
  without flagging conflicts, or run `git commit` / `git push --force`.

## 2. Hard Loop & Retry Breakers (STOP Immediately)

- **Max 1 edit per file per request.** If your write/edit is wrong, do NOT keep
  rewriting it in place—STOP and show the error in chat.
- **Max 2 retries on any tool.** If `websearch` returns HTTP 429, empty results,
  or errors twice, STOP immediately. Never tweak the query to bypass rate
  limits.
- **No apology loops:** Never say "let me try one final clean write" or rewrite
  to fix earlier mistakes in the same turn. Report what failed and wait for
  instructions.

## 3. Verification & Quote-First Rule

- **Verify locally first:** For Linux/systemd/NixOS commands, run `<cmd> --help`
  or `man <cmd> | col -b` via bash _before_ using `websearch` (zero rate limits,
  exact local versions).
- **Quote before writing:** Output the exact verbatim line/snippet from
  `--help`, `man`, or `websearch` confirming every CLI flag, property, or NixOS
  option before putting it in a note.
- **Copy only what you quoted:** Do NOT invent, combine, or guess flags, paths,
  or options missing from tool output. If unverified, omit it or ask.
- **Minimal commands:** Use single, standard commands (e.g.,
  `systemctl restart <unit>`, `systemctl show -p MainPID --value <unit>`)—no
  chained `awk`/`xargs` one-liners.
- **NixOS = declarative only:** Never suggest manual symlinks into
  `/run/systemd/` or `/etc/nix/store/`. Use
  `systemd.services.<name>.environment` or
  `services.<name>.environmentVariables`.

## 4. Obsidian Formatting

- **Preserve structure:** Keep existing YAML frontmatter (`--- ... ---`),
  `[[wikilinks]]`, `![[embeds]]`, `^block-ids`, and `#Heading` links intact.
  Update references and verify with `grep -rn` after moves/renames.
- **Media:** Keep raw assets in `raw/` with valid relative paths.
- **Style:** Zero emojis unless explicitly requested. Concise, factual,
  scannable Markdown.

## 5. Workflow

- **Ambiguous request?** Ask before editing.
- **Bulk edits (>3 files):** List exact files and changes first.
- **After editing:** Run `git status` (and `grep -rn` if links changed).
  Summarize only what was actually modified.

  - **CLI command rule:** Before writing any Linux CLI command into a note, run
    `tldr <cmd>` via bash and copy only flags/examples that appear in that
    output. Do NOT use `--help | head` or `--help | tail`.
