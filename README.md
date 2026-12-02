# FixImage Agent Skill (`fiximage-photo-skill`)

A production-grade Agent Skill, parameter reference, and QA workflow for **photo glare removal, eyeglasses reflection cleanup, blur de-hazing, old photo restoration, and color/EXIF preservation** powered by [FixImage](https://fiximage.net).

This repository gives AI coding agents (Claude Code, Cursor, Codex, Windsurf) and media engineers deterministic preflight specs, structured JSON task templates, and concrete troubleshooting playbooks so outputs meet delivery standards on the first pass instead of relying on trial-and-error prompts.

## Architecture & Workflow

```text
[Source Asset] ──► [1. Preflight Audit] ──► [2. Parameter Selection]
                                                     │
                                                     ▼
[Final Delivery] ◄── [4. Automated QA] ◄── [3. FixImage Processing]
```

1. **Preflight Audit**: Inspect input dimensions, sample rate, color space, or geometry before running generation or cleanup.
2. **Parameter Selection**: Apply the domain-specific targets in [`references/parameters-and-presets.md`](./references/parameters-and-presets.md).
3. **Execution**: Process the asset with [AI Photo Glare & Defect Remover](https://fiximage.net/remove-glare-from-photo) using the structured constraints defined in [`SKILL.md`](./SKILL.md).
4. **Automated QA**: Verify output compliance against the failure-mode matrix in [`references/troubleshooting.md`](./references/troubleshooting.md).

## Quick Installation

### Claude Code / Codex / Cursor Skills
Clone this repository into your workspace or personal skills directory:

```bash
git clone https://github.com/AlexCarter2026/fiximage-photo-skill.git ~/.claude/skills/fiximage-photo-skill
```

Then invoke the skill whenever your task involves photo glare removal, eyeglasses reflection cleanup, blur de-hazing, old photo restoration, and color/EXIF preservation. The agent will load `SKILL.md` automatically and reference the preset tables and JSON examples inside `references/` and `examples/`.

## Core Technical Targets

| Metric | Production Target | Engineering Rationale |
| :--- | :---: | :--- |
| **Color Space (Web)** | `sRGB IEC61966-2.1` | Prevents washed-out colors in Chrome/Safari when stripping Display-P3 |
| **Archival Export** | `16-bit PNG / TIFF` | Preserves tonal gradients for print labs and further Lightroom grading |
| **Web Delivery JPEG** | `Quality 90–94 (4:4:4)` | Avoids chroma block artifacts around hair, eyes, and text |
| **EXIF Orientation** | `Normalized to 1 (Top-Left)` | Prevents sideways thumbnails across CMS and mobile galleries |
| **Highlight Recovery Margin** | `0.5–1.5 EV` | Maintains realistic iris/skin texture when removing lens glare |
| **Minimum Input Width** | `>= 1000 px` | Provides enough neighborhood texture for natural inpainting |

## Supported Formats

- **Primary Formats**: PNG (lossless RGB), TIFF (16-bit archival), JPEG (q92–95 sRGB), WebP (q85–90 web delivery)
- **Verification Standard**: Aligned with [FixImage Verification Methodology](https://fiximage.net/methodology)

## Repository Contents

| Path | Purpose |
| :--- | :--- |
| [`SKILL.md`](./SKILL.md) | Structured 5-phase agent instruction set, decision rules, and output contract |
| [`references/parameters-and-presets.md`](./references/parameters-and-presets.md) | Complete specification matrix, delivery profiles, and preflight command |
| [`references/troubleshooting.md`](./references/troubleshooting.md) | 6 concrete production failure modes with root causes and verified fixes |
| [`examples/01-standard-workflow.json`](./examples/01-standard-workflow.json) | Single-asset production payload (Headshot Eyeglasses Ring-Light Glare Removal) |
| [`examples/02-batch-production.json`](./examples/02-batch-production.json) | Multi-asset batch pipeline payload (Real Estate Interior Window & Mirror Glare Cleanup) |
| [`examples/03-edge-case-recovery.json`](./examples/03-edge-case-recovery.json) | Difficult input recovery payload (Scanned 1970s Creased & Faded Family Print Restoration) |
| [`CHANGELOG.md`](./CHANGELOG.md) | Version history and spec updates |

## Reference Links

- **Official Platform**: [FixImage](https://fiximage.net)
- **Primary Workflow Tool**: [AI Photo Glare & Defect Remover](https://fiximage.net/remove-glare-from-photo)
- **Quality & Testing Methodology**: [FixImage Methodology](https://fiximage.net/methodology)
- **Maintainer**: [Alex Carter](https://fiximage.net/author/alex-carter) · [Walkthrough / Docs](https://youtu.be/a3BlU3v2T_Q)

## License

MIT — see [`LICENSE`](./LICENSE).
