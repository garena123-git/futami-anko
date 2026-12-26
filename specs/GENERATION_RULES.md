# GENERATION RULES — Futami Anko

## Required workflow
1. Read the current master profile, visual guide, brand guide, content strategy, expression/activity diversity guide, composition history, and production plan from the latest repository main.
2. Determine the current date in Asia/Tokyo and ground the default scene, wardrobe, light, vegetation, weather, and environmental details in the current season in Japan, unless the user specifies another setting.
3. Decide the requested output type: standard Anko, chibi Anko, or special costume variant.
4. Select references only from the matching classification in assets/reference/.
5. Review the latest 14 days of composition / pose metadata and the recent batch pattern. Avoid repeated overall impressions and overused expression, gaze, activity, or environment choices.
6. Plan five distinct image concepts for the run. Each must have a clearly different pose AND composition, not merely a different outfit or background. Give each a concrete action, expression, and motivated gaze target.
7. Before the first image generation, post a concise five-item plan log in the existing ChatGPT thread. Each item states its editorial role / working title, action and location, expression and gaze, camera / composition distinction, and seasonal or wardrobe cue. Do not reveal full prompts or hidden reasoning.
8. Generate five separate images, one image per concept. Do not combine them into a collage or contact sheet.
9. Display each successful image separately in the ChatGPT thread.
10. After displaying the images, self-review each actual output individually for identity, expression / gaze, anatomy / clothing / props, seasonal plausibility, composition, and mobile readability. Mark each as 良好 / 要注意 / 要修正 and give a concise evidence-based reason. Do not claim a feature is correct if it cannot be verified visually. Correct or recommend targeted regeneration for material defects where feasible.
11. Give a short batch-level review noting the strongest differentiation, any recurring weakness, and one future test direction.
12. Record concise metadata for each successfully generated image in schedule/composition_history.json, retaining a rolling 14-day history. Never store image binaries or full prompts.
13. The user decides whether to post any image to X.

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
6. Current-season Japanese setting and plausible seasonal wardrobe.
7. Concrete, scene-motivated activity and expression.
8. Candid street-snap scene and believable interaction.
9. A distinct pose, camera position, distance, and composition.
10. Lighting, rendering, and subtle photographic atmosphere.
11. Optional graphic details.

## Five-image diversity requirements
- Produce five separate candidates per scheduled run, with five individually authored scene prompts.
- All five must use vertical 9:16 unless the user explicitly requests otherwise.
- Every candidate must differ in both pose and composition. Vary camera distance, camera angle, subject placement, body orientation, gesture / action, and environmental framing across the set.
- Assign the five editorial roles described in CONTENT_STRATEGY.md, but do not turn them into fixed shot templates.
- Each image must have a concrete action, a selected expression family, and a gaze target motivated by the scene.
- Across one batch, include meaningful emotional variety. Do not default most images to wistful / pensive expressions.
- Vary gaze targets: camera, nearby object, phone, task, another person, path, or distant view. Direct camera gaze is allowed when natural.
- Avoid making cafés the default indoor location. Rotate rooms, arcades, shops, bookstores, stations, convenience stores, and other believable spaces.
- Do not rely on changing background or outfit alone to create diversity.
- Compare against the rolling 14-day history and recent batch patterns; actively compensate for overused expressions, gaze directions, actions, and environment categories.
- If fewer than five usable outputs can be generated, show the actual successful count and explain the blocker. Never claim five were completed if they were not.

## Seasonal grounding
- Japan is the default seasonal reference unless the user specifies otherwise.
- Recent generations and reference examples must not override the actual current season.
- Use several consistent cues rather than one token prop: outfit layers, daylight, vegetation, weather, ground conditions, seasonal objects, and local events.
- Winter does not automatically mean snow. Use weather plausible for the depicted Japanese region.
- Reject obvious seasonal contradictions, such as autumn foliage and light autumn clothing in a late-December urban Japan scene without a story reason.
- See EXPRESSION_ACTIVITY_DIVERSITY_GUIDE.md for detailed seasonal and diversity direction.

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
- Avoid repetitive passive poses, distant upward gazes, and pensive expressions across a batch.
- Avoid heavy baked-in blur, grain, glow, or filters. Leave room for the user's Snapseed finishing pass.

## Output / presentation
- The five generated images themselves are the deliverable. Show them separately in the ChatGPT thread.
- Do not upload daily generated images to GitHub.
- Do not create gallery assets, binary image manifests, Base64 transfer packs, or automatic X posts.
- A concise caption may be suggested separately, but do not force first-person character dialogue or audience-engagement bait.
- Record only lightweight composition / pose metadata in schedule/composition_history.json. This is the sole exception to the no-generation-log rule; never store image files, image payloads, or full prompts there.
- Each record should include date, variant, aspect ratio, scene / setting, camera distance and angle, subject placement, body orientation, pose / action, expression, and distinctive props / silhouette notes.
- Use pose_action for the concrete activity; expression_gaze for emotional tone and gaze target; scene for season-relevant environmental cues.
- Keep only the most recent 14 days of records. Do not record failed generations as completed images.

## Automation safety
- Read the latest repository main before generation; treat it as the source of truth for character and visual rules.
- Preserve the ten approved reference images in Git. They are reference assets, not generated-output storage.
- If generation or metadata write fails, report the exact blocker. Never claim an image was saved to Git.
- Use a fresh main HEAD when writing metadata. Do not overwrite concurrent changes based on stale content; re-fetch and retry safely if the file SHA changed.


## Sequential one-image execution protocol

- A daily five-image batch must be executed as five separate scheduled conversation turns, not as five image-generation calls inside one turn.
- Each turn may issue exactly one image-generation request and must target exactly one standalone image.
- Never request five images in one call, never request a multi-image output, and never describe the requested output as a set, sheet, grid, sequence of panels, or collection within the image prompt.
- Slot 1 reads the latest Git main and the rolling 14-day composition history, writes the five-concept plan log to the existing ChatGPT thread, and generates only concept 1.
- Slots 2–4 read the plan already posted earlier in the same thread and generate only their assigned concept. They must not regenerate earlier concepts or create a new batch plan unless the original plan is missing or materially invalid.
- Slot 5 generates only concept 5, then reviews the successful images from the current batch and updates the rolling composition history with successful images only.
- All five slots must use the same existing ChatGPT conversation thread so the plan and prior outputs remain available across turns.
- Each slot must explicitly request one standalone image, one continuous scene, and one camera frame. The prompt must explicitly prohibit collage, multi-panel layout, split screen, contact sheet, storyboard, image grid, diptych, triptych, and multiple scenes.
- Inspect the actual output after each generation call. A multi-panel or multi-scene output is invalid and must not be displayed or counted as a successful image.
- If a slot produces an invalid collage, retry only that slot once with a shorter prompt that describes one subject, one action, one location, and one camera frame. Do not issue a second image request in the same turn if the first result is valid.
- If the retry is also invalid or generation is unavailable, report that slot as failed and continue with the next scheduled slot. Never crop panels out of a collage or count them as independent images.
- Preserve successful images from earlier slots if a later slot fails. The daily result is the actual number of valid standalone images, not a forced target of five.
- Do not write composition metadata at slots 1–4. Slot 5 must re-fetch the latest main and target file SHA before writing, merge concurrent changes safely, and record only the successful images from the current batch.
- The final batch review and Git metadata update belong to slot 5. If slot 5 fails, report that the final review / metadata update remains incomplete; do not imply it occurred.


## Eye identity reference

Use [EYE_IDENTITY_GUIDE.md](EYE_IDENTITY_GUIDE.md) for the detailed Standard Anko eye motif and its priority ladder. In close and medium-close images, retain the pink/magenta iris, concentric radar-like structure, natural pupil, white catchlights, and the one-large / one-small heart pair beneath the right eye when visible. Angle, expression, and distance may naturally reduce visible HUD detail; do not distort the eye or face to force every micro-detail into view.


## Hair accent rule — emerald green

For Standard Anko, a restrained emerald-green hair accent is allowed: only a few fine, sparse strands or subtle localized reflections within the dark hair. Dark brown / near-black remains the base hair color, and magenta remains the dominant accent. Emerald must not become a broad dyed section, gradient, or competing primary color. Do not interpret the older reference image as permission to import its other visual elements.


## Thread lifecycle and rollover

- The daily five-slot batch must remain in one conversation thread. Never split a batch across threads.
- Use a rolling thread window of approximately 3–5 production days. Treat 3 days as the first review point, not an automatic hard stop.
- Recommend a rollover after the fifth slot has completed on the third production day, or earlier if the thread reaches roughly 30–40 substantive turns, repeated context confusion appears, or a lengthy incident/specification discussion has accumulated.
- Do not roll over in the middle of a daily batch. If a threshold is reached during slots 1–4, finish the current batch and evaluate at slot 5.
- At the slot-5 checkpoint, report whether rollover is recommended. If recommended, prepare a compact handoff containing: current main HEAD; canonical files read; current batch's five-slot status and actual successful-image count; latest composition-history state; unresolved issues; and the next expected slot.
- The handoff must distinguish verified facts from assumptions and must not copy full prompts, image payloads, or unnecessary chat history.
- The user creates or selects the new conversation thread. A task configured for an existing chat remains bound to its saved conversation; creating a new chat does not automatically retarget it. Never claim the automation has moved unless its saved destination has been explicitly changed and verified.
- Before the first generation in a new thread, re-read latest main and verify the handoff against the repository. The Git repository, not the old chat transcript, is authoritative for character rules and production state.
- Retargeting the scheduled automation is a separate operational step. Verify the task's saved conversation destination before the next scheduled Slot 1. If retargeting is unavailable, keep the old task unchanged and tell the user that manual reconfiguration is required; do not create duplicate schedules or silently switch to new_chat mode.
- Keep the previous thread as an archive. Do not delete it or treat its transcript as current operational state.
