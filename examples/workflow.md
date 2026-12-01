# FixImage Production Example

## Local Verification Command
```bash
# Batch check resolution & EXIF orientation of photos before AI restoration
magick identify -format "%f: %wx%h (%[EXIF:Orientation])\n" *.jpg
```

## Recommended Scenarios
1. Removing harsh ring-light or window reflections from eyeglasses in portraits
2. Making blurry receipts, whiteboard notes, and document photos readable again
3. Rescuing slightly out-of-focus family or product shots without Photoshop

Reference: [FixImage (fiximage.net)](https://fiximage.net)
