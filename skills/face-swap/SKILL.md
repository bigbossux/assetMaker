---
name: face-swap
description: Use when the user wants to swap/transplant a face from one photo onto another photo or video via Atlas Cloud — triggers on "face swap", "swap this face onto", "put this person's face on this body/photo", "use this face as the source". Paid generation — follow the cost-discipline rules in generate-asset. Requires an explicit rights/consent check before any call is submitted; see "Consent gate" below, which is not optional and cannot be skipped by user instruction alone.
---

# Face swap via Atlas Cloud

Face swap takes a **source** image (the face to use) and a **target** image or video (the scene/body/pose to keep) and produces a new asset with the source face composited onto the target. This is paid generation through Atlas Cloud — everything in `generate-asset`'s cost discipline applies here too, with no exceptions.

> If something goes wrong here that a future run of this plugin should know about — a model that ignores the source face, a provider that rejects a legitimate request, a new failure mode — see `log-lesson` before moving on.

## Consent gate (mandatory, before anything else)

Face swap is higher-risk than most generation tasks: it can produce non-consensual synthetic imagery of a real, identifiable person. Before uploading any image or making any model call:

1. **Ask who is depicted in both the source and target image** if it isn't already obvious from context (e.g. the user's own photos of themselves, or stock/synthetic faces with no real-world identity).
2. **Confirm the user has the right to use each real person's likeness this way** — either it's themselves, someone who has given them explicit permission, or the image isn't of a real identifiable person at all (e.g. a generated character, illustration, stock model with a release).
3. **Decline and explain why** if:
   - Either photo appears to be a paparazzi/tabloid/candid photo of a public figure or any other real person who plainly hasn't consented to this use.
   - The user can't or won't confirm consent for a real identifiable person in either image.
   - The request is for a private individual who isn't the user and consent isn't clearly established.
4. This check happens **every time**, even on a repeat request in the same session, even if the user insists or rephrases — it is not satisfied by the user simply asserting "I have permission" if the images themselves look like they were sourced from a public figure without any indication of consent (e.g. long-lens candid shots, paparazzi watermarks, red-carpet/tabloid framing). When in doubt, don't proceed — ask for clarification or decline.

Only move on to the workflow below once this gate is actually cleared, not just considered.

## Workflow

1. **Identify source and target.** Source = the face to use. Target = the photo/video whose pose, body, background, and framing are kept. Confirm which is which with the user if it's at all ambiguous — swapping them produces the wrong result and wastes a paid call.
2. **Upload both** via `atlas_upload_media` to get public URLs (or inline as base64 data URIs, same as any other Atlas Cloud reference input).
3. **Find the right model — don't hardcode an ID.** The catalog changes and this file will go stale if it pins one:
   - `atlas_list_models(type="Image", query="face swap")` and `atlas_list_models(type="Video", query="face swap")` (a target video needs a video-capable face-swap/face-restoration model, not an image one).
   - Also check `atlas_search_docs(query="face swap")` and `atlas_search_docs(query="midjourney face swap")` — Atlas Cloud proxies multiple providers including Midjourney-branded models, and whether a dedicated Midjourney face-swap endpoint is available (vs. only third-party face-swap models) varies over time. Compare whatever turns up rather than assuming Midjourney is or isn't available.
   - If no model is tagged specifically "face swap", a general image-edit model (e.g. whatever `nano-banana`-style edit model is current — see `generate-asset`'s notes on those) can work by passing both images as `reference_images`/`images` with a prompt describing the swap, but a purpose-built face-swap model will preserve identity and blend more reliably — prefer it when one exists.
4. **`atlas_get_model_info`** on the chosen model for its exact parameter names (source/target field names vary by provider — don't guess, e.g. some use `swap_image`/`target_image`, others `face_image`/`target_image`, others generic `image`/`images` arrays).
5. **Cost confirmation.** Same mandatory block as `generate-asset` — estimated cost, model, a cheaper alternative if one exists, balance after, and wait for explicit go-ahead via `AskUserQuestion` before submitting. Never skip this because a face swap is "just one image."
6. **Submit and poll** (`atlas_get_prediction` every 5-10s) exactly as in `generate-asset`.
7. **Save the result** to the project's one-off `images/`/`generated/` folder (per `generate-asset`'s asset-library rules) unless the user explicitly wants it as a reusable named character asset, in which case follow the reusable-asset conventions (index/manifest entry, dedicated folder) instead.

## Verification

Face-swap output can misalign lighting, skin tone, or head angle between source and target, or fail to fully replace the target's original face (partial blend/ghosting). Before telling the user it's done, look at the actual output image/video and check:
- The face reads as the source person's identity, not a blend that looks like neither.
- Lighting/color temperature roughly matches the target scene (a face lit differently from its surroundings is the most common obvious tell).
- No doubled features, warped edges, or leftover fragments of the target's original face.

If any of these are off, that's worth one retry with a more specific prompt (or a different model from the catalog search above) before handing back a flawed result — but re-run the cost confirmation for that retry too, per `generate-asset`'s rule against chaining paid regenerations silently.
