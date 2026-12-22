# GENERATION RULES — Futami Anko

## Required workflow
1. Read the current master profile, visual guide, brand guide, content strategy, composition history, and production plan from the latest repository main.
2. Decide the requested output type: standard Anko, chibi Anko, or special costume variant.
3. Select references only from the matching classification in assets/reference/.
4. Review the latest 14 days of composition / pose metadata. Avoid a new image that gives a similar overall impression to a recent one.
5. Plan five distinct image concepts for the run. Each must have a clearly different pose AND composition, not merely a different outfit or background.
6. Generate five separate images, one image per concept. Do not combine them into a collage or contact sheet.
7. Review each image for identity consistency, anatomy, styling, candid-photo quality, composition, and mobile-feed readability.
8. Display the five separate outputs directly in the ChatGPT conversation / scheduled task thread.
9. Record concise metadata for each successfully generated image in schedule/composition_history.json, retaining a rolling 14-day history. Never store the image binary itself.
10. The user decides whether to post any image to X.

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
4. Black / magenta palette, with only a tiny emerald accent.
5. Restrained accessory styling.
6. Candid street-snap scene and believable interaction.
7. A distinct pose, camera position, distance, and composition.
8. Lighting, rendering, and subtle photographic atmosphere.
9. Optional graphic details.

## Five-image diversity requirements
- Produce five separate candidates per scheduled run, with five individually authored scene prompts.
- All five must use vertical 9:16 unless the user explicitly requests otherwise.
- Every candidate must differ in both pose and composition. Vary at least camera distance, camera angle, subject placement, body orientation, gesture / action, and environmental framing across the set.
- Use a mix such as close environmental portrait, three-quarter candid, full-body walking / interaction, side-profile moment, and over-shoulder or low/high-angle scene. These are examples, not a fixed rotation.
- Do not make five near-identical portraits with only facial expressions or props changed.
- Compare against the rolling 14-day history and reject concepts that repeat a similar silhouette, gesture, camera angle, crop, or subject-to-background arrangement.
- Keep enough variation across the five candidates themselves; avoid repeating the same pose family within one run.
- If fewer than five usable outputs can be generated, show the actual successful count and explain the blocker. Never claim five were completed if they were not.

## Visual identity and styling rules
- Standard Anko has long dark brown / near-black hair and vivid pink / magenta eyes.
- Black / charcoal is the dominant clothing palette; magenta / hot pink is the signature accent.
- Emerald green may appear only as a very small highlight or reflection. It must remain rare.
- Keep the candid street-snap impression: Anko should look as though she exists in the environment and the image captures a real moment, rather than always posing for a character sheet.
- Default aspect ratio is vertical 9:16.
- Earrings / piercings: maximum two per ear.
- Other accessories must remain restrained and coordinated. Do not overload the face, neck, wrists, hands, or outfit with decorative items.
- Do not add text, logos, or watermarks unless the brief explicitly requests them.

## Negative / avoidance guidance
- Do not drift into a different character or unrelated hair / eye colors.
- Avoid generic school-uniform styling unless specifically requested.
- Avoid excessive accessory density, especially around the face.
- Avoid malformed hands, fused fingers, broken jewelry, impossible straps, and inconsistent clothing construction.
- Avoid excessive sexualization; keep styling tasteful and fashion-led.
- Avoid static catalog / character-sheet posing as the default; favor believable candid moments.
- Avoid heavy baked-in blur, grain, glow, or filters. Leave room for the user's Snapseed finishing pass.

## Output / presentation
- The five generated images themselves are the deliverable. Show them separately in the ChatGPT thread.
- Do not upload daily generated images to GitHub.
- Do not create gallery assets, binary image manifests, Base64 transfer packs, or automatic X posts.
- A concise caption may be suggested separately, but do not force first-person character dialogue or audience-engagement bait.
- Record only lightweight composition / pose metadata in schedule/composition_history.json. This is the sole exception to the no-generation-log rule; never store image files, image payloads, or full prompts there.
- Each record should include date, variant, aspect ratio, scene / setting, camera distance and angle, subject placement, body orientation, pose / action, expression, and distinctive props / silhouette notes.
- Keep only the most recent 14 days of records. Do not record failed generations as completed images.

## Automation safety
- Read the latest repository main before generation; treat it as the source of truth for character and visual rules.
- Preserve the ten approved reference images in Git. They are reference assets, not generated-output storage.
- If generation or metadata write fails, report the exact blocker. Never claim an image was saved to Git.
- Use a fresh main HEAD when writing metadata. Do not overwrite concurrent changes based on stale content; re-fetch and retry safely if the file SHA changed.
