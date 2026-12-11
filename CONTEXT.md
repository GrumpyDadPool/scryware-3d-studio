# Scryware 3D Studio: context

Last verified against GitHub main: 2026-12-11 (head `4c946cc`,
2026-11-17). Recheck before citing. Rules live in `AGENTS.md`.

## Identity

- Public Windows GUI (PyQt6, `main.py`, `gui/`, `backend/`) that
  remote-controls WSL2 via `wsl.exe`: TRELLIS.2 image-to-3D, SkinTokens
  auto-rigging, and an embedded Mixamo browser tab. WSL scripts and
  patches live in `wsl/`; `install.ps1` is the hardware-probing
  installer with a pre-flight checklist.
- `docs/game-ready-pipeline-spec.md` holds the method notes, including
  the production run that built a game cast as 3D models in
  October-November 2026 (settings and review gates in the README's
  "In production" section).
- Maintainers: shared rules live in `SHARED-RULES.md` in the private
  scryware-games-hub (canonical home decided 2026-12-11).

## State on 2026-12-11

- Releases: v1.0 (2026-11-09), v1.1 (2026-11-16), v1.2 (2026-11-17),
  each a versioned zip on GitHub Releases. Main's last commit is the
  2026-11-17 docs sweep after v1.2. The README title still says "(v1)".
- Open PRs when checked: none; main was the only branch. No CI
  workflows and no test suite in the repo.
- Requirements per README: Windows 10 21H2+ or 11, virtualization,
  NVIDIA GPU with WSL CUDA (about 12 GB VRAM for Fast 512, 20 GB or
  more for the 1024 tiers), about 50 GB free disk, a HuggingFace
  account with the gated DINOv3 license accepted. Optional BRIA-RMBG
  2.0 access improves background removal.

## Not verified

- A clean-machine install of v1.2, or current TRELLIS.2, SkinTokens,
  and Mixamo behavior; upstream may have moved since November.
- Whether a next version is planned, and who owns the lane: PM to name
  it. Do not treat quiet since 2026-11-17 as archived; only the owner
  archives a project.
