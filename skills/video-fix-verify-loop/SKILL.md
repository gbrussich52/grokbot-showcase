---
name: video-fix-verify-loop
description: >-
  use this when building or repairing a generated or edited video (loops, rides,
  long ambient videos) that must actually work before upload: iterate cheaply
  until every check passes, then render final quality
---
# Video fix-verify loop

The owner wants it right, and wants usage spent with care. Do not stop at a list of defects. Own the result.

1. Write a pass/fail checklist from the brief before rendering. Examples: seamless loop join (speed within 5% of the mean, overlays unchanged), no stutter or speed jump (smooth frame-diff and flow speed curve), no morphing or warping, fixed landmarks, visible motion where the brief asks for it, effects present.
2. Test cheap: 640x360, high CRF (about 30), ultrafast preset. Test single sections or 10-20 s chunks before a full run. Make one full low-res run only once the sections pass.
3. For each failing check, fix it and re-test. Before calling a defect unfixable, try several approaches: cut around it, swap in a cleaner span or segment, hold or blend, re-time, patch with a still plate plus parallax, composite. Log what you tried.
4. Verify with metrics (frame diff, flow) plus stills and contact sheets. Use a video-review model at normal speed as a cross-check only; it samples about 1 fps and misjudges motion.
5. Only when every check passes, render the final at full quality (source resolution or better, CRF about 18, slow preset, light denoise/sharpen if it helps). Keep a smaller copy for transfer when files exceed tool limits.
6. Report the checklist with evidence for each item, then the preview. Nothing is uploaded or published without the owner's yes.
