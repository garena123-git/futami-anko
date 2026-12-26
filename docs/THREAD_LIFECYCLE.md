# THREAD LIFECYCLE — Futami Anko Production

## Purpose
Keep the daily visual production thread coherent without allowing an indefinitely long transcript to become the source of truth. GitHub main remains authoritative; a conversation thread is a temporary production workspace and archive.

## Rollover cadence
- Review for rollover after **3 completed production days**. This is the first checkpoint, not an unconditional cut-off.
- The normal operating window is **3–5 production days**.
- Also review when the thread reaches approximately **30–40 substantive turns**, or sooner if context confusion, repeated corrections, or a long incident investigation makes the working context unreliable.
- Do not count short acknowledgements as substantive turns. Turn count is a soft signal, not a strict counter.
- Never split a daily five-slot batch across threads. If a threshold is reached during slots 1–4, finish the batch and decide after Slot 5.

## Slot-5 decision
At the end of Slot 5, state one of:
- **CONTINUE** — thread is still clear and within the operating window.
- **ROLLOVER RECOMMENDED** — a threshold has been reached or context quality is degrading.

When rollover is recommended, prepare a concise handoff with:
1. Current main commit SHA and verification time (Asia/Tokyo).
2. Canonical files read from latest main.
3. Current batch date and Slot 1–5 completion status.
4. Actual count of valid standalone images; list failed or retried slots.
5. Composition-history update status and resulting commit SHA, if any.
6. Unresolved issues, blockers, and decisions still awaiting the user.
7. The next expected slot and its expected JST time.
8. Explicit reminder that the existing automation is still bound to its saved conversation until separately changed and verified.

Do not include full generation prompts, image binaries, Base64, or a transcript dump.

## New-thread start procedure
1. The user creates/selects the new conversation thread.
2. Paste or carry over the handoff summary.
3. Before generating, fetch latest GitHub main and re-read the relevant canonical files, production plan, and composition history. The repository supersedes stale chat details.
4. Validate the handoff's commit SHA and batch status against Git. Correct discrepancies rather than inheriting them.
5. Confirm the new thread is ready for the next complete daily batch; do not begin halfway through a batch.

## Automation destination safety
- An automation configured with thread_mode=existing_chat remains associated with its saved conversation ID. Creating a new chat does not automatically move it.
- Retarget the automation only through an explicitly supported task update flow and verify the saved destination afterward. Do not infer success from a successful chat creation or from editing the prompt.
- If the available automation update interface cannot change the conversation destination, do not create a duplicate task or switch to new_chat (that would create separate threads per run and break the five-slot continuity). Keep the current automation in place and tell the user manual reconfiguration is needed.
- Confirm the saved destination before the next Slot 1. If it still points to the archived thread, pause or leave it unchanged according to the user's explicit decision; never silently let the user believe it moved.

## Archive policy
- Keep the old thread as a historical record.
- Do not use the old transcript as a substitute for current Git state.
- Do not delete old threads as part of routine rollover.

## Ownership boundaries
- GitHub stores canonical character rules, production instructions, approved references, and lightweight 14-day composition metadata.
- ChatGPT threads display generated images and hold the temporary batch plan/review context.
- The user decides when to create the new thread and whether to publish images to X.
