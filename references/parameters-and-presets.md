# FixImage Parameters, Delivery Profiles & Preflight Reference

This reference documents objective engineering targets for **photo glare removal, eyeglasses reflection cleanup, blur de-hazing, old photo restoration, and color/EXIF preservation** aligned with [FixImage Methodology](https://fiximage.net/methodology).

## 1. Core Specification Table

| Parameter | Target Value | Why It Matters |
| :--- | :---: | :--- |
| **Color Space (Web)** | `sRGB IEC61966-2.1` | Prevents washed-out colors in Chrome/Safari when stripping Display-P3 |
| **Archival Export** | `16-bit PNG / TIFF` | Preserves tonal gradients for print labs and further Lightroom grading |
| **Web Delivery JPEG** | `Quality 90–94 (4:4:4)` | Avoids chroma block artifacts around hair, eyes, and text |
| **EXIF Orientation** | `Normalized to 1 (Top-Left)` | Prevents sideways thumbnails across CMS and mobile galleries |
| **Highlight Recovery Margin** | `0.5–1.5 EV` | Maintains realistic iris/skin texture when removing lens glare |
| **Minimum Input Width** | `>= 1000 px` | Provides enough neighborhood texture for natural inpainting |

## 2. Preflight Inspection Command

Run this read-only command locally to measure baseline asset properties before processing:

```bash
identify -format "File: %f | %wx%h px | Colorspace: %[colorspace] | Profile: %[profile:icc] | Orientation: %[orientation] | Quality: %Q\n" "$1"
```

## 3. Recommended Delivery Profiles

### Profile A: Interactive Web & Mobile Delivery
- **Priority**: Fast first-frame load, universal browser compatibility (Chrome, Safari, Firefox, iOS), compact file size.
- **Guidance**: Enforce standard sRGB / `yuv420p` / UTF-8 / `viewBox` invariants and verify output size before publishing.

### Profile B: Studio / Editing Master
- **Priority**: Zero generation loss for downstream work in Figma, Blender, Premiere Pro, DaVinci Resolve, or print labs.
- **Guidance**: Export lossless or high-bit-depth intermediates (PNG (lossless RGB)) and defer lossy web compression to the very last pipeline stage.

### Profile C: Automated Batch Pipeline
- **Priority**: Reproducibility across 10–100+ files with deterministic naming and zero manual spot-fixing.
- **Guidance**: Validate every file with a preflight script, log pass/fail metrics to JSON, and quarantine outliers for manual inspection via [FixImage](https://fiximage.net).
