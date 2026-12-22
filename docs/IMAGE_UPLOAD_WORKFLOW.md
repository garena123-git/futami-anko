# WebP Image Upload Workflow

This procedure is adapted from the verified direct Git Data API upload workflow used in `garena123-git/seven-sisters` (see its `docs/GITHUB_WEBP_UPLOAD.md`). It is tailored for this repository and the ChatGPT Files Library transfer path.

## Scope
Use for adding binary WebP reference images or gallery images to `garena123-git/futami-anko`. Text files should use the ordinary GitHub Contents API. Do not use this procedure for PNG/JPEG unless the image is intentionally converted to WebP first.

## Export standard
- Preserve the image aspect ratio.
- Prefer WebP, quality 84 for newly converted production images.
- Keep the longest dimension at or below 1536 px unless a specific project brief requires otherwise.
- Do not upscale a small preview and treat it as a high-resolution master.
- The ten initial references supplied on 2026-12-22 were already WebP-encoded and are uploaded without re-encoding, preserving their original bytes.

## 1. Stage the image
Run from a Node.js environment with the staging script in this repository:

```bash
node scripts/stage-webp-upload.mjs /absolute/path/to/image.webp
```

Optionally specify a new empty output directory as the second argument. The script:
- validates the RIFF/WebP signature;
- creates Base64 text chunks of 12,000 characters (a multiple of four);
- writes `chunk-0001.txt`, `chunk-0002.txt`, etc.;
- writes `manifest.json` with byte count, Base64 length, SHA-256, Git Blob SHA, and per-chunk length/SHA-256;
- refuses to overwrite a non-empty staging directory.

It does not access GitHub or modify the repository.

## 2. Transfer through the Files Library
Upload every numbered chunk and the manifest as plain-text files into a temporary, uniquely named Files Library folder. Preserve zero-padded filenames and exact numeric order. Keep different source images in separate subfolders.

Do not paste a large Base64 payload into a terminal or a tool field that may truncate it. Do not omit chunks. Do not change their contents.

## 3. Read back and validate
Read all chunks from the Files Library in numeric order and concatenate exactly. Remove only CR and LF characters if the Files transport inserted line breaks.

Validate against `manifest.json` before any GitHub write:
1. expected chunk count;
2. per-chunk character count and SHA-256;
3. total Base64 character count;
4. valid Base64 alphabet and padding;
5. decoded byte count;
6. decoded image SHA-256;
7. Git Blob SHA, calculated as SHA-1 of `blob <byte-count>\\0` followed by the raw image bytes.

If any check fails, stop. Re-stage from the preserved source image; never guess or repair Base64.

## 4. Create the Git Blob
Call GitHub `create_blob` with the complete reconstructed Base64 and `encoding: "base64"`. The returned Git Blob SHA must exactly match `git_blob_sha` in the manifest. Stop if it differs.

## 5. Commit all related files atomically
Immediately before writing:
1. fetch the latest `main` ref;
2. fetch the exact parent commit and its tree SHA;
3. inspect the current reference index / gallery manifest for duplicate paths or IDs;
4. prepare the image entries and any metadata changes.

Create a new tree based on the fetched tree containing all new image blobs and related index/manifest changes. Create one commit whose parent is the fetched `main` head. Update `main` using the connector's guarded compare-and-swap operation: `force: true` together with `expected_sha: <exact fetched HEAD>`. Never use force without expected_sha. On a lease conflict, stop, re-fetch main, rebuild from the new tree, and retry only with the new expected SHA.

For a batch of related references, prefer one tree and one commit containing all image blobs and the updated reference index.

## 6. Verify after commit
Re-fetch each committed image as Base64 and verify decoded byte count, SHA-256, and Git Blob SHA. Re-fetch the updated index and confirm each entry points to the expected committed path and classification. A successful ref update alone is not sufficient evidence of a successful upload.

## 7. Cleanup
Only after all committed images and metadata pass read-back verification, remove the temporary chunk and manifest files from the Files Library. Keep the original source images and repository assets. Never delete unrelated Library files.

## Failure recovery
- A read timeout or temporary API error may be retried after classifying the failure.
- If a chunk is missing or damaged, recreate the transfer pack from the original image into a new empty folder.
- If GitHub's write response is lost, inspect the latest branch and target paths before retrying; do not create duplicate commits blindly.
- If the branch lease conflicts, rebuild from the latest main. Never retry against stale state.
- If hash, byte count, or content signature checks fail, do not write to GitHub.
- Report the exact failed validation stage and do not call an unverified upload successful.

## Initial reference classification
- Standard Anko: reference image numbers 01, 02, 03, 07, 09, 10.
- Chibi Anko: 04, 05, 06; chibi proportions only.
- Reaper cosplay Anko: 08; special costume only.
- Never mix these classes in a generation prompt unless a deliberate hybrid is explicitly requested.


## Verified run in this repository (2026-12-22)

- Repository: `garena123-git/futami-anko`
- Reference batch: 10 source WebP images (6 Standard Anko, 3 Chibi Anko, 1 Reaper cosplay).
- Transfer: 142 numbered Base64 chunks plus 10 manifests, using 12,000-character chunks through a temporary Files Library folder.
- Integrity before Git write: chunk count, each chunk character length, total Base64 length, Base64 alphabet/padding, and reconstructed Git Blob SHA compared with the source staging manifest. All ten Git Blob SHA values matched.
- Repository commit: `d0a17fa5e85a4c016a93d049a0abb848ea8d4c1a`.
- Post-commit verification: all ten image paths were fetched from `main`; every returned Git Blob SHA matched the expected SHA in `assets/reference/reference_manifest.json`.
- Temporary transfer folder `/FutamiAnkoUpload/2026-12-22` was deleted after verification.
- The original source files were already WebP and were not re-encoded.

The byte-level Git Blob SHA is the authoritative comparison for confirming that GitHub stored the same decoded binary bytes as the staged source. The SHA-256 values are also retained in the reference manifest for independent audit and future transfer checks.


## Scope clarification for daily generation

This Git upload workflow is for **approved reference assets and manual maintenance only**. The daily ChatGPT Anko generation task must display generated images directly in its ChatGPT thread and must not upload generated image outputs or create gallery entries in this repository. The only permitted per-run record is the lightweight pose / composition metadata in `schedule/composition_history.json`, retained for 14 days; do not store image binaries, full prompts, or general generation logs. The ten approved references remain versioned under `assets/reference/`.
