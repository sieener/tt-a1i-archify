# sieener/tt-a1i-archify: fork notes

Fork of [tt-a1i/archify](https://github.com/tt-a1i/archify), a plugin for Claude Code, Codex, Pi and
Antigravity. Licensed Apache-2.0 as upstream; files below were modified (Apache-2.0 §4b).

- **Upstream base:** tag `v3.3.5`, commit `9045d28304f325409b5170198633bb653fc203b9`.
- **Version scheme:** `<upstream version>-sieener.<N>`, now `3.3.5-sieener.3`. Tags: `v<version>` and the plugin
  tag `tt-a1i-archify--v<version>`.
- **Branch:** `fork/sieener`.

## Local edits (re-apply at the next sync)

1. **Layout.** `archify/` and `archify-pr/` moved to `skills/archify/` and `skills/archify-pr/`
   (pure rename commit). `archify-pr` still finds the core at `../archify`.
2. **Paths.** Tests, CI, scripts and workspace files that named the old folders now name `skills/archify`.
   Files: `scripts/*`, `test/*`, `.github/*`, `integrations/*`, `tools/*`, `website/scripts`, `website/test`,
   `package.json`, `pnpm-workspace.yaml`, `pnpm-lock.yaml` importer keys, `.gitignore`, `.gitattributes`. Mechanical
   substitution; watch for regex literals ending in `archify/`, `HEAD:archify` refs and diagnostic codes such as
   `archify-pr/core-skill-missing`, which must stay unprefixed.
3. **Modes.** Explainer and PR modes default to `on-demand`; the agent tells the person the
   `[archify explainer: <mode>]` / `[archify pr: <mode>]` line and never writes a global rules file. Files:
   `skills/archify/SKILL.md`, `skills/archify-pr/SKILL.md`, `skills/archify/references/explainer-authoring.md`,
   `skills/archify/pr/preflight.mjs` (default policy), `test/pr-preflight.test.mjs`, `test/skill-metadata.test.mjs`.
4. **Update check opt-in.** Runs only with `ARCHIFY_UPDATE_CHECK_ENABLED=1` (`ARCHIFY_UPDATE_CHECK_DISABLED=1` still
   wins). Files: `skills/archify/scripts/check-update.mjs`, `skills/archify/bin/delivery-update.mjs`,
   `skills/archify/bin/update-notice.mjs`, `skills/archify/references/update-awareness.md`, the Update awareness
   paragraph of `skills/archify/SKILL.md`, `test/update-notifier.test.mjs`, `test/delivery-update.test.mjs`,
   `test/update-notice.test.mjs`. The install hint in `skills/archify-pr/bin/archify-pr.mjs` and
   `skills/archify-pr/SKILL.md` points at this fork's README; `test/skill-installation.test.mjs` follows.
5. **Antigravity size limit.** `skills/archify/SKILL.md` under 24,000 bytes: the Code Analysis and Optional viewer
   capabilities sections moved verbatim to `skills/archify/references/code-analysis-entry.md` and
   `viewer-capabilities.md`, with pointers left.
6. **Description.** `skills/archify/SKILL.md` frontmatter `description` rewritten shorter; sends a diagram drawn
   from a description to the `diagram-design` skill.
7. **Manifests.** Root `package.json` is `archify` at the fork version with a `files` list; added
   `.claude-plugin/plugin.json` and `marketplace.json`, `.codex-plugin/plugin.json`,
   `.antigravity-plugin/plugin.json`. CI install filter `archify-repository` became `"{.}"` (`.github/workflows/ci.yml`,
   `test/ci-scope.test.mjs`) because the root package was renamed.
8. **Docs.** This file; fork note and support table at the top of `README_EN.md` (mode and update-check paragraphs
   edited); a line in `NOTICE`.

9. **Installer security check.** The ai-dotfiles installer blocks a plugin holding an invisible character
   (zero-width, bidirectional, U+2060–2064, BOM). `skills/archify/modules/code-analysis/vendor/deps.cjs` had 16 inside
   string literals (an HTML-entity table); each is written as its `\uXXXX` escape, the same string. Re-run after
   regenerating the vendor bundle. `package.json` `files` leaves out `skills/archify/modules/code-analysis/test/`,
   whose BOM fixtures also trip the check.

## Not done

- The other README languages, `llms.txt`, `AGENTS.md` and `CLAUDE.md` still describe upstream behaviour and paths.
- `DEFAULT_MANIFEST_URL` and the update-notice prompt URLs still name archify.si; they are reached only when the update
  check is switched on.
