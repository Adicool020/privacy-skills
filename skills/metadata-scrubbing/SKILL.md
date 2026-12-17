---
name: metadata-scrubbing
description: "Strip identifying metadata before sharing files and photos."
---

# Metadata Scrubbing

Strip identifying metadata before sharing files and photos.

## Workflow

1. Check EXIF location, device, and timestamp fields in photos before posting.
2. Inspect document properties: author, revision history, tracked changes.
3. Remove embedded thumbnails that may show the uncropped original.
4. Verify the scrubbed copy, not the original, is what gets uploaded.
5. Keep originals private when the metadata itself is sensitive.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Protect your own data and data you are entrusted with. Privacy hygiene is not a license to evade lawful obligations or other people's consent.
- Document what was actually tested, with dates and versions, so results stay reproducible.
