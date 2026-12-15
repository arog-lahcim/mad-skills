---
name: mad-update-skills
description: >-
  Sync Mad Skills from the remote git repository or from GitHub Releases. Use
  when the user asks to update global skills, sync Mad Skills, pull Mad Skills,
  refresh skills under ~/.cursor/skills/Mad-Skills, Claude Code
  (~/.claude/skills) or Warp/agents per-skill links, Hermes external_dirs, or
  refresh Claude Desktop / cloud skill uploads.
---

# Update Mad Skills

Refresh Mad Skills on the chosen host.

## Host selection

If unclear, ask once: **Cursor**, **Claude Code**, **Claude Desktop**,
**Hermes Agent**, **Warp**, or **multiple**.

## Linked catalogs (with every pull)

One clone can serve several hosts. Cursor and Hermes find new skill folders on
their own; Claude Code and Warp need one symlink per skill. So whichever host the
user named, a pull of a local clone also covers every catalog already linked to
that clone.

1. **Before the pull**, check `~/.claude/skills/`, `~/.warp/skills/` and
   `~/.agents/skills/` for `mad-*` symlinks that resolve into the clone. Skip a
   catalog that has none: linking it would be a new install.
2. For each linked catalog, run
   `./scripts/link-skills.sh --target <catalog> --dry-run` from the clone root.
   `link` lines at this point are skills the catalog was already missing.
3. **After the pull**, if the dry run showed no `link` lines, run
   `./scripts/link-skills.sh --target <catalog>` to add the new skills. If it did,
   the user may have linked only some skills on purpose: name the missing ones and
   ask before linking.
4. If the script reports `conflict` for a slot, stop and ask before moving or
   removing the real path; there is no `--force`.
5. Report `mad-*` symlinks whose target no longer exists (the skill was renamed or
   removed upstream), and ask before deleting them.

Skip re-linking if the user forbids it.

## Cursor

Prefer the global install:

```bash
~/.cursor/skills/Mad-Skills
```

That path should be a symlink to the Mad-Skills clone. If it is missing, stop and
tell the user to install first via
[INSTALL.md](https://raw.githubusercontent.com/arog-lahcim/mad-skills/main/INSTALL.md)
(repo: https://github.com/arog-lahcim/mad-skills). Do not create a new clone or
symlink unless the user asks you to follow that install guide.

### Steps

1. `cd` into `~/.cursor/skills/Mad-Skills` (resolve the symlink; work in the real repo).
2. Check status: `git status -sb`. If there are local commits ahead of origin,
   uncommitted changes, or an unexpected branch, report that and ask before
   continuing — do not discard or overwrite local work.
3. Do the dry run from **Linked catalogs**, then pull with network access:

```bash
git pull
```

4. Confirm success with `git status -sb` and list installed skills (`*/SKILL.md`
   under the Mad-Skills root).
5. Re-link the other hosts that use this clone, following **Linked catalogs**.
6. Tell the user the result briefly: already up to date, or what changed. Mention
   reloading Cursor / **Customize → Skills** only if skills were added or removed.

## Claude Code

Claude Code (the CLI and the Code tab of the Claude desktop app) reads personal
skills from `~/.claude/skills/<skill-name>/SKILL.md`, so it uses the same
per-skill symlinks as Warp. It does not use skill zips.

### Steps

1. Resolve the Mad-Skills clone: `readlink ~/.claude/skills/mad-update-skills`, or
   any other `mad-*` link there. If there is none, point the user at INSTALL.md
   rather than inventing a path.
2. `cd` into that clone. Check `git status -sb`; ask before discarding local work.
3. Do the dry run from **Linked catalogs**, then `git pull` with network access.
4. Re-link with `./scripts/link-skills.sh --target ~/.claude/skills`, following
   **Linked catalogs**.
5. Tell the user briefly: already up to date, or what changed. If skills were added
   or removed and the current session does not show them, a new session will.

If the same skill was also uploaded through **Customize -> Skills**, the Code tab
can list it twice and the uploaded copy does not follow `git pull`. Tell the user
which one is duplicated so they can remove the upload.

## Warp

Warp uses the **Agent Skills catalog** layout (`<catalog>/<skill-name>/SKILL.md`)
via per-skill symlinks from `scripts/link-skills.sh` (typically
`~/.warp/skills/` or `~/.agents/skills/`). Updates come from `git pull` in the
Mad-Skills clone those links point at. Catalog vs Cursor repo-folder layouts and
overlap rules: see INSTALL.md / README **Agent Skills catalogs**.

If Cursor also uses `~/.cursor/skills/Mad-Skills`, prefer `~/.warp/skills/` for
Warp and do not also keep the same `mad-*` skills under `~/.agents/skills/` or as
per-skill `~/.cursor/skills/mad-*`.

### Steps

1. Resolve the Mad-Skills clone: follow one skill symlink
   (e.g. `readlink ~/.warp/skills/mad-update-skills` or
   `~/.agents/skills/mad-update-skills`), or ask the user for the clone path /
   target dir if unclear. Point them at INSTALL.md rather than inventing a path.
2. `cd` into that clone. Check `git status -sb`; ask before discarding local work.
3. Do the dry run from **Linked catalogs**, then `git pull` with network access.
4. Re-link with `./scripts/link-skills.sh --target <dir>`, following **Linked
   catalogs**. Existing symlinks already track the clone content; this only adds
   links for new skill dirs, so it is part of a normal sync, not a fresh install.
5. Tell the user briefly: already up to date, or what changed. Mention fully
   quitting and reopening Warp, then `oz agent skills` (or asking the Warp agent
   what skills it sees) if skills were added or removed. Do **not** use
   `oz agent list` for skills (that lists named/cloud agents).

## Hermes Agent

Hermes does not use the Cursor skills symlink. Prefer the Mad-Skills clone listed
under `skills.external_dirs` in `~/.hermes/config.yaml`.

### Steps

1. Read `~/.hermes/config.yaml` and resolve the Mad-Skills path from
   `skills.external_dirs` (or ask the user if none is listed — point them at
   INSTALL.md rather than inventing a path).
2. `cd` into that clone. Check `git status -sb`; ask before discarding local work.
3. `git pull` with network access, with the re-link from **Linked catalogs**.
4. Confirm with `hermes skills list` (or `/skills`) that Mad Skills still appear.
5. Tell the user briefly: already up to date, or what changed. Mention a new
   session or `/reset` if skills were added/removed and the current session looks
   stale.

Do not wipe unrelated Hermes config keys while syncing.

## Claude Desktop / cloud

This covers Claude chat and cloud sessions. For Claude Code on this machine, see
**Claude Code** above.

Claude does not use the Cursor skills symlink. Sync by replacing uploaded skills
from the latest GitHub Release:

1. Open https://github.com/arog-lahcim/mad-skills/releases and identify the latest
   release (or the version the user named).
2. Download individual `mad-*.zip` assets, or `mad-skills-all.zip` and unpack so
   each skill folder contains `SKILL.md`.
3. Guide the user to **Customize → Skills** and upload/replace each skill.
4. If a local Mad-Skills clone exists and the user prefers local packaging,
   run `bash scripts/package-skill-zips.sh` from the repo root after `git pull`,
   then upload from `dist/`.
5. Tell the user briefly which release/version was used and that they may need to
   re-enable skills after upload.

## Do not

- Force-pull, reset, or stash unless the user explicitly asks
- Push, commit, or edit skills as part of this sync
- Create a fresh Cursor symlink / Claude Code or Warp target tree / Hermes
  `external_dirs` entry unless the user asks to install (re-running
  `link-skills.sh` on a catalog already linked to the clone, to pick up **new**
  `mad-*` dirs after pull, is allowed)
- Assume Claude Desktop or Hermes reads `~/.cursor/skills/`
- Assume Cursor reads `~/.hermes/skills/`
- Assume Warp reads the Cursor `Mad-Skills` folder symlink (it needs per-skill
  `mad-*` links under a Warp-scanned directory)
- Link the same Mad Skills into both `~/.agents/skills/` (or per-skill
  `~/.cursor/skills/mad-*`) and `~/.cursor/skills/Mad-Skills` without warning
  about Cursor duplication
