# GENERATION RULES — Futami Anko

## Required workflow
1. Read the current master profile, visual guide, brand guide, and content strategy from the latest repository main.
2. Decide the requested output type: standard Anko, chibi Anko, or special costume variant.
3. Select references only from the matching classification in assets/reference/.
4. Review the latest images visible in the current generation thread, when available, and avoid repeating the same outfit, pose, camera distance, and scene.
5. Generate the image directly in the ChatGPT conversation / scheduled task thread.
6. Review identity consistency, anatomy, styling, composition, and mobile-feed readability.
7. Display the finished image in the thread. The user can decide whether to post it to X.

## Reference selection rules
- Standard Anko: use references 01, 02, 03, 07, 09, and 10.
- Chibi Anko: use references 04, 05, and 06 only for chibi proportions and expression.
- Reaper cosplay Anko: use reference 08 only for the special costume concept.
- Never mix chibi references into a standard Anko generation.
- Never treat the reaper cosplay as standard everyday clothing.
- If the intended type is unclear, default to standard Anko and use standard references only.
- If binary reference images can be visually opened in the scheduled run, use the matching image(s) as image references. If they cannot be opened, use the repository's detailed Visual Guide and Reference Index, and do not claim direct pixel-level reference comparison was performed.

## Prompt priorities
1. Correct variant classification and character identity.
2. Face and proportion consistency for that variant.
3. Hair and eye identity anchors.
4. Wardrobe and accessory direction.
5. Pose, expression, and scene.
6. Camera, lighting, rendering, and background.
7. Optional graphic details.

## Negative / avoidance guidance
- Do not drift into a different character or unrelated hair/eye colors.
- Avoid generic school-uniform styling unless specifically requested.
- Avoid excessive accessory density around the face.
- Avoid malformed hands, fused fingers, broken jewelry, impossible straps, and inconsistent clothing construction.
- Avoid excessive sexualization; keep styling tasteful and fashion-led.
- Do not add text, logos, or watermarks unless the brief explicitly requests them.

## Output / presentation
- The generated image itself is the deliverable. Show it directly in the ChatGPT thread.
- Do not upload daily generated images to GitHub.
- Do not create or update gallery assets, generation logs, Base64 transfer packs, image manifests, or Git commits for daily generations.
- Do not automatically post to X.
- An optional short caption may be suggested separately, but do not force first-person character dialogue or audience-engagement bait.
- The scheduled run should create at most one new image per run and state its theme / variant in a concise note.

## Automation safety
- Read the latest repository main before generation; treat it as the source of truth for character and visual rules.
- Preserve the ten approved reference images in Git. They are reference assets, not generated-output storage.
- If generation fails, report the blocker in the thread. Never claim an image was saved to Git.
