---
description: "Self-healing sync that reconciles the project's auto-load files and constitution with the mde preset."
user-invocable: false
---

# MDE Sync

Hook command. Fires before Spec Kit work to keep the project's AI auto-load files and constitution in sync with the mde preset. Self-healing: runs every time, re-injects markers that are missing or out of date, no-ops when everything is already in place.

This command is registered as a `before_*` hook in [extension.yml](../extension.yml). It runs automatically before `/speckit-specify`, `/speckit-clarify`, `/speckit-plan`, `/speckit-tasks`, `/speckit-analyze`, `/speckit-checklist`, `/speckit-implement`, and `/speckit-constitution`.

## User Input

$ARGUMENTS

## Configuration

Read `.specify/extensions/mde/mde-config.yml` if it exists. The config controls hook behavior.

```yaml
sync:
  enabled: true                          # Master toggle for this hook
  targets:
    "CLAUDE.md": true                    # Per-file toggle (ignored if file is absent)
    "AGENTS.md": true
    "GEMINI.md": true
    ".specify/memory/constitution.md": true
  refresh_drifted: true                  # Whether to restore drifted marker blocks
  verbosity: "summary"                   # silent | summary | verbose
```

If the config file is missing, use these defaults. If present, parsed values override defaults.

If `sync.enabled` is `false`, exit immediately with `mde.sync: disabled by config; skipped` (or nothing if `verbosity: silent`). Do not block the original command.

## Pre-check

Confirm the mde preset is installed at the standard location:

```text
.specify/presets/mde/RULES.md
```

The preset path is fixed by Spec Kit convention. If you need the preset elsewhere for development, set up a symlink at `.specify/presets/mde/` pointing to your source.

If absent, the preset is not installed in this project. Exit silently with a single line: `mde.sync: preset not installed; skipped`. Do not block the original command.

If present, continue.

## Version compatibility check

The extension's `extension.yml` declares a required preset version under `requires.preset:`. Read both files and compare:

```text
.specify/presets/mde/preset.yml             - look for `version: "X.Y.Z"`
.specify/extensions/mde/extension.yml          - look for `requires.preset.version: ">=X.Y.Z"`
```

Apply semver-style comparison:

- If the installed preset version satisfies the requirement → continue normally.
- If the installed preset is **older** than required → emit `mde.sync: preset version <found> is older than required <requirement>; canonical markers may reference files that don't exist in this preset`. Continue with the rest of sync, but flag this in the response so the user knows the marker block may point at stale paths.
- If the installed preset is **newer** by a major version → emit `mde.sync: preset version <found> is newer than the extension's tested range <requirement>; behavior may differ`. Continue.
- If either file is unreadable or the version string is missing → emit `mde.sync: preset version unknown; skipping compatibility check` and continue.

Compatibility issues are warnings, not blockers — sync still tries to do its job.

## Targets

Check each of these files. The exact set is intentional — auto-load files vary by AI tool (Claude / Codex / Gemini), and the user may switch tools at any time, so all four are checked every fire:

```text
CLAUDE.md                                  - Claude Code auto-load
AGENTS.md                                  - Codex auto-load
GEMINI.md                                  - Gemini Code Assist auto-load
.specify/memory/constitution.md            - project constitution (preset reference block)
```

For each target file:

- If `sync.targets[<file>]` is `false` in config, skip; record `disabled`.
- If the file does not exist on disk, skip; record `absent`.
- Otherwise process per the algorithm below.

We never pre-emptively create auto-load files. A missing file means that AI tool isn't being used in this project.

## Marker block — auto-load files (`CLAUDE.md` / `AGENTS.md` / `GEMINI.md`)

Use this exact text. The `<!-- mde-preset:start -->` / `<!-- mde-preset:end -->` pair makes the block bounded so re-injection replaces, not appends.

```text
<!-- mde-preset:start -->
This project uses the mde preset.

Before any action that creates, modifies, or removes files, agents MUST consult:

- .specify/presets/mde/RULES.md
- .specify/presets/mde/IMPACT_ANALYSIS.md
- .specify/presets/mde/QUESTION_POLICY.md
- .specify/presets/mde/RESOLUTION.md
- .specify/presets/mde/PRESET_VALIDATION.md
- .specify/presets/mde/templates/constitution-template-mde-addendum.md
- .specify/memory/constitution.md (Principle X — Preset Authority)

The constitution-template-addendum holds the mde principles (including Principle X). It is the source of truth even if the actual constitution has not yet been authored via /speckit-constitution.

Do not read from .specify/presets/mde/docs/ — that folder is human reference only.
The preset's commands/ folder governs slash-command behavior; the /speckit.mde.* wrappers delegate to it.
<!-- mde-preset:end -->
```

## Marker block — constitution (`.specify/memory/constitution.md`)

Same bounded markers, slightly different framing scoped to the constitution context. This block does not replace the constitution's own Principle X if the mde constitution-template-addendum has already been applied — it's a small reference block at the end of the file that names the preset entry points.

```text
<!-- mde-preset:start -->
## mde Preset Reference

This project incorporates the mde preset. Principle X (Preset Authority) is binding.

Authoritative preset sources:

- .specify/presets/mde/RULES.md
- .specify/presets/mde/IMPACT_ANALYSIS.md
- .specify/presets/mde/QUESTION_POLICY.md
- .specify/presets/mde/RESOLUTION.md
- .specify/presets/mde/PRESET_VALIDATION.md
- .specify/presets/mde/templates/constitution-template-mde-addendum.md

If this constitution does not yet contain a Principle X (Preset Authority) section because /speckit-constitution has not been run under preset authority, the addendum file above is the binding source until it is.

The preset's commands/ folder governs slash-command behavior.
.specify/presets/mde/docs/ is human reference only — agents must not read from it.
<!-- mde-preset:end -->
```

## Algorithm

For each target file (in order: `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `.specify/memory/constitution.md`):

1. Apply the target-toggle / file-existence checks above. If skipping, record `disabled` or `absent` and move on.
2. Read the file content.
3. Locate the marker pair `<!-- mde-preset:start -->` / `<!-- mde-preset:end -->`.
4. Decide the action:
   - **Both markers present, content between them matches the canonical block byte-for-byte** → no-op; record `ok`.
   - **Both markers present, content has drifted from the canonical block** →
     - if `sync.refresh_drifted: true`: replace the entire block (start marker through end marker, inclusive) with the canonical block; record `refreshed`.
     - if `sync.refresh_drifted: false`: leave the block alone; record `drifted` (no-op, but flagged).
   - **Markers absent** → append one blank line plus the canonical block to the end of the file; record `injected`.
   - **Only one marker present (corrupt state)** → strip the orphan marker, then inject the full block; record `refreshed`.
5. Write the file back only when content changed.

Do not modify any content outside the marker block. Do not reorder or rewrite the file's existing content.

## Load into current context

After reconciling the markers, read the preset entry points into the current AI session's context. Without this step, the markers we just wrote only take effect at the *next* session start — the command running right now would otherwise execute without preset coverage.

Read these files into the active context:

```text
.specify/presets/mde/RULES.md
.specify/presets/mde/IMPACT_ANALYSIS.md
.specify/presets/mde/QUESTION_POLICY.md
.specify/presets/mde/RESOLUTION.md
.specify/presets/mde/PRESET_VALIDATION.md
.specify/presets/mde/templates/constitution-template-mde-addendum.md
.specify/memory/constitution.md
```

The constitution-template-addendum is included because the actual constitution at `.specify/memory/constitution.md` may not have had the addendum merged in yet — this happens only when `/speckit-constitution` runs under preset authority. Loading the addendum directly ensures Principle X (Preset Authority) and the other mde principles are in context regardless of whether `/speckit-constitution` has ever been invoked. The constitution itself is still loaded so any project-specific overrides or project-authored content is available alongside the addendum.

Do not paraphrase or summarize them — load the raw content. Treat them as authoritative for the command that runs immediately after this hook.

This makes the hook do double duty: it heals the durable wiring (auto-load files + constitution reference block) AND primes the current command's context. From the next session onward, the auto-load files cover session-start loading; this in-session read prevents a one-command coverage gap on the first run after install or after an engine switch.

## Constitution caveat

If `.specify/memory/constitution.md` already contains a section titled `## Principle X` or `## X. Preset Authority` (from the mde constitution-template-addendum), the sync reference block at the end of the file is supplementary — it does not duplicate or override the addendum. The addendum is the binding rule; this block is a quick pointer for agents that read the constitution lazily.

## Final response

Verbosity is controlled by `sync.verbosity` in config (default: `summary`).

- **`silent`**: print nothing. Exit cleanly.
- **`summary`** (default): print one block with per-target status:

  ```text
  mde.sync:
  - CLAUDE.md: ok | injected | refreshed | drifted | absent | disabled
  - AGENTS.md: ok | injected | refreshed | drifted | absent | disabled
  - GEMINI.md: ok | injected | refreshed | drifted | absent | disabled
  - .specify/memory/constitution.md: ok | injected | refreshed | drifted | absent | disabled
  ```

- **`verbose`**: print the summary plus, for each `injected` or `refreshed` target, the path of the canonical marker block source so the user can audit. Use this only when troubleshooting.

Keep the user's attention on the original command's response, not the hook's bookkeeping.
