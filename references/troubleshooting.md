# FixImage Production Troubleshooting Matrix

Common real-world failure modes encountered during **photo glare removal, eyeglasses reflection cleanup, blur de-hazing, old photo restoration, and color/EXIF preservation**, along with root causes and verified remedies.

| # | Observed Symptom | Root Cause | Verified Fix |
| :-: | :--- | :--- | :--- |
| 1 | **Plastic or over-smoothed skin around eyeglasses after glare removal** | Over-broad mask covering eyebrows and cheek texture | Keep glare repair focused on the specular lens reflection while preserving natural pore and lash texture. |
| 2 | **Shifted eye gaze or mismatched pupil color** | Severe whiteout completely obscuring both iris and pupil | Inspect eye symmetry at 200% zoom and compare against another frame from the same burst if available. |
| 3 | **Washed-out colors after uploading repaired JPEG** | Source iPhone HEIC/Display-P3 profile stripped without converting to sRGB | Convert ICC profile explicitly to sRGB before saving web JPEGs. |
| 4 | **Halos around high-contrast edges during deblurring** | Excessive unsharp mask radius (> 2.0 px) applied after AI deblur | Skip secondary sharpening or keep radius <= 0.8 px at low amount. |
| 5 | **Loss of original capture date & GPS metadata** | Web export strips EXIF tags by default | Copy original DateTimeOriginal back via exiftool -TagsFromFile if archiving family photos. |
| 6 | **Banding in restored sky or studio backdrop** | Repeated 8-bit JPEG re-compression | Perform repair on lossless PNG/TIFF and compress to JPEG only as the final delivery step. |

## Escalation Checklist

When an input still produces artifacts after applying the table above:
1. **Inspect the raw source** before any conversion — confirm it has not been re-compressed multiple times by messaging apps or social downloads.
2. **Isolate one variable at a time** — test a 5-second clip, single crop, or single icon before re-running a full batch.
3. **Cross-check delivery specs** against [FixImage Verification Methodology](https://fiximage.net/methodology) and test in the actual target player, slicer, browser, or print preflight tool.
