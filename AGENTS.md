# Scryware 3D Studio: agent instructions

Read this file and `CONTEXT.md` first, then `README.md` and
`docs/game-ready-pipeline-spec.md` for the area you are touching. This
repo is public. Verify live branch and open PRs before editing; dirty
work is preserved, never reset or cleaned.

## Shared rules

Maintainers: the canonical shared rules home is `SHARED-RULES.md` in
the private scryware-games-hub repo (decided 2026-12-11). This file stands
on its own for anyone without that access. Precedence: the owner's
active ruling, then this repo's AGENTS/CONTEXT, then verified live
state for facts, then shared rules. Flag conflicts; do not silently
pick a side.

## Product rules

- Windows GUI for a local 3D asset pipeline: TRELLIS.2 generation and
  SkinTokens rigging in WSL2, plus an embedded Mixamo browser tab.
  Generation and rigging run on the user's machine; do not add cloud
  generation, telemetry, or accounts without a ruling. Any analytics
  would need consent and disclosure before collection.
- The installer is a trust surface. `install.ps1` probes hardware,
  shows a pre-flight checklist, and runs nothing until the user clicks
  Install. Keep that order. Anything that installs software, writes
  `%USERPROFILE%\.wslconfig`, needs administrator rights, or downloads
  gigabytes must stay visible in the pre-flight and in the README.
- Gated models stay gated: the user accepts the DINOv3 license and
  supplies their own HuggingFace token. Never bundle model weights,
  tokens, or a way around a license gate. Check a model's license
  before adding it to the pipeline.
- Secrets never enter the repo. `.mcp.json` keeps its environment
  variable placeholder; real tokens live in the user's environment.
  `machine-profile.json`, logs, outputs, and virtual environments are
  per-machine state and stay uncommitted.
- Honest hardware guidance: VRAM tiers and disk figures in the README
  come from the probe and real runs. Do not lower a requirement on
  paper that was not proven on that hardware.

## Verification

- There is no CI and no test suite in this repo as of 2026-12-11, so
  say exactly what you ran: syntax checks, a GUI launch, a WSL stage,
  or a full generation, on what hardware. A script that parses is not
  a pipeline that works. Installer changes need at least a dry read of
  the pre-flight path and a statement of what was not run.
- Generated assets are judged by looking at them, at full size, not by
  a finished progress bar.

## Git and release

- Small single-theme PRs by default. Ready, reviewed work merges
  without waiting on the owner. Merging is not publishing.
- Releases are GitHub Releases with a versioned zip. A new release
  needs the version, notes that match the code, and a smoke check of
  the packaged zip. Public copy beyond plain release notes needs the
  owner's exact approval.
- Money, credentials/accounts, deletions, third-party commitments,
  archive/retirement, and anything that would greatly change the
  outcome go to the owner.
