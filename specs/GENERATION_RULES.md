# GENERATION RULES — Futami Anko

## Required workflow
1. Read the current master profile and visual guide.
2. Decide the requested output type: standard Anko, chibi Anko, or special costume variant.
3. Select references only from the matching classification.
4. Select one content theme from the content strategy.
5. Generate the image.
6. Review identity consistency, anatomy, styling, composition, and mobile-feed readability.
7. Register only accepted outputs in the gallery and record generation metadata.

## Reference selection rules
- Standard Anko: use references 01, 02, 03, 07, 09, and 10.
- Chibi Anko: use references 04, 05, and 06 only for chibi proportions and expression.
- Reaper cosplay Anko: use reference 08 only for the special costume concept.
- Never mix chibi references into a standard Anko generation.
- Never treat the reaper cosplay as standard everyday clothing.
- If the intended type is unclear, default to standard Anko and use standard references only.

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

## Output metadata
For every accepted image, record:
- asset filename
- creation date and time (JST)
- theme / category
- variant (standard / chibi / special-costume)
- aspect ratio
- prompt or prompt file reference
- reference assets used
- review status
- short notes on deviations or successful experiments

## Automation safety
A scheduled run must not overwrite existing gallery assets. Use unique filenames. If image generation or repository upload is unavailable, report the blocker and do not claim the image was saved.
