---
name: generate-asset
description: Use when the user wants to generate an image, video, or audio/voice clip via Atlas Cloud — triggers on "generate a video", "generate an image", "create a voiceover", "make an animation", "render this scene", "text to speech this line", or any request to produce a new visual/audio asset with AI. Also use when deciding which Atlas Cloud model to use for a generation task. Do not use for editing/resizing/reframing existing footage — see edit-video for that (it's free, no API cost).
---

# Generate an asset via Atlas Cloud

Atlas Cloud (`mcp__atlascloud__*` tools, or direct REST fallback — see below) provides image, video, and audio (TTS) generation across many provider models. This skill is paid generation — follow the cost discipline below on every call, no exceptions.

> If something goes wrong here that a future run of this plugin should know about — an unexpected cost, a model behaving unlike its schema, a new failure mode — see `log-lesson` before moving on.

## Before generating anything: cost discipline (mandatory)

1. **Check current balance.** `atlas_get_balance`, or if that tool is failing auth (see Troubleshooting below), `curl -H "Authorization: Bearer $ATLASCLOUD_API_KEY" https://api.atlascloud.ai/public/v1/balance`.
2. **Survey alternatives.** Call `atlas_list_models` filtered to the relevant type (Image/Video/Audio) — do not default to the first or most-familiar model. Compare at least one cheaper option against whatever you'd naturally reach for.
3. **Pricing is not the flat headline price.** The "$X/request" shown by `atlas_get_model_info` is a floor, not the real cost for video especially — video billing scales with resolution × duration (tokens). A 9s/1080p `reference-to-video` render has cost roughly $2–3 in practice; a 4s/1080p render roughly $1–1.5; 720p is meaningfully cheaper than 1080p for the same duration. Use `atlas_get_model_costs` (needs `start_date`/`end_date`, e.g. today's date for both) against recent history if you want a real empirical anchor instead of guessing.
4. **Always show a price confirmation before generating — Higgsfield-style.** Don't just mention cost in passing inside a longer message; surface it as its own clear, structured block the user can't miss, every single time, no exceptions for "small" or "obviously cheap" calls either. Use this shape:

   ```
   💰 Estimated cost: $X.XX
      Model: <model id> (<resolution>, <duration>s if video)
      Cheaper option: <alt model id> — $Y.YY (<tradeoff: e.g. "720p instead of 1080p, softer text">)
      Balance after: $Z.ZZ of $B.BB remaining

   Proceed with <model id>, or use the cheaper option?
   ```

   Then actually wait for the answer — use `AskUserQuestion` when there's a real choice to make (e.g. proceed vs. cheaper alt vs. cancel), not a plain yes/no buried in prose.

5. **Get explicit go-ahead before submitting.** Do not chain multiple paid regenerations back-to-back (e.g. iterating on a prompt fix, lip-sync, an artifact) without re-running the price confirmation and checking in on cost after each one — a single silent retry loop can burn a large fraction of a budget in a few requests.
6. **Prefer cheap validation first.** If testing whether a prompt fix works, use a shorter duration / lower resolution / single test frame before committing to a full-price full-resolution run — and still show the price confirmation for that cheap test, not just the final run. But don't treat the full-price run as a pure quality upsize of the validated one: these models have no seed/determinism parameter, so resubmitting identical `reference_images`/`reference_audios`/`prompt` at a higher resolution is a fresh generation, not a re-render — it can shift lip-sync timing, drop or change background details (e.g. animated UI elements), and reintroduce limb/artifact hallucinations that the validated version didn't have. Re-run the same lipsync/composition/artifact verification on the final render before shipping it; don't assume it carries over.

## Generation workflow

1. Identify asset type (Image / Video / Audio) and pick a candidate model via `atlas_list_models(type=...)` or `atlas_search_docs(query=...)`.
2. `atlas_get_model_info(model=...)` for the exact parameter schema — required vs optional fields vary a lot between models. Don't guess parameter names.
3. For image/audio reference inputs from local files, either use `atlas_upload_media` (returns a public URL) or inline as a base64 data URI (`data:image/png;base64,...`) directly in the request body — both work for `reference_images`/`reference_audios`/`images` style fields on most models.
4. Submit the generation call. It returns a prediction `id` immediately (status `processing`) — this is async.
5. Poll `atlas_get_prediction(prediction_id=...)` (or `GET /api/v1/model/prediction/{id}` / `/result/{id}` directly) every ~5-10s until `status` is `completed`/`succeeded`/`failed`/`timeout`. Don't poll faster than every 5s.
6. Download `outputs[]` URLs to the project's asset folder once complete — see "Reusable asset library" below for *where*, since it depends on whether this is a reusable named asset or a one-off.

## Before generating video specifically

Video is the most expensive asset type here, and mistakes in it (wrong composition, wrong voice) are the most expensive to redo. Two cheap checks up front catch most of that before spending on the actual render:

**Storyboard preview.** Before submitting a video generation, ask the user whether they want a storyboard preview first — don't assume either way. If yes: generate a still image (a cheap image-model call, using the same reference images and describing the same key composition/framing the video prompt would produce) representing the scene's opening or key frame, and get the user's approval on it before generating the actual video. A still image is a small fraction of the cost of the video it's previewing — catching a wrong character pose, bad framing, or off-brand background here is far cheaper than discovering it after a full video render. If the user declines, proceed straight to video generation with the normal price confirmation.

**Voice preview.** If the video includes dialogue/narration, never feed a voice straight into a video generation without the user having heard it first. Generate the voice line(s) as a standalone audio clip (see the TTS models in `atlas_list_models(type="Audio")`), tell the user where the file is, and explicitly ask them to listen and confirm it fits the character before it's used in any video generation — you cannot listen to audio yourself, so this has to be a real pause-and-wait step, not something you approve on the user's behalf. This is also far cheaper than video, and re-generating just the voice if it's wrong costs a fraction of re-generating the video that used it.

Both of these are one-time costs per reusable character/voice (see "Reusable asset library" below) — once a voice or a character's visual key frame is approved, reuse it rather than re-previewing every single scene.

## Reusable asset library

Before generating, check whether what's needed already exists — reusing a prior asset is free, regenerating it is not.

**Reusable, named assets** — characters/personas, voices, brand assets (logo, recurring intro/outro, established palette) — get generated once and kept:
- Save them under a dedicated, persistent library location in the project (e.g. `ad-assets/characters/`, `ad-assets/voices/`, `ad-assets/brand/` — match whatever convention the project already uses; ask if none exists yet rather than inventing a new one silently).
- Write or update an index/definition file alongside them (a `characters.json`-style manifest: appearance, personality, role, reference image path, `voice_id` used) so both you and the user can see what's already available without re-reading every file.
- Before generating a new character/voice/brand asset, check this index first. If something close already exists, ask whether to reuse it, adapt it, or genuinely make something new — don't silently regenerate a near-duplicate.

**Simple/one-off images** — anything generated for a single use that isn't meant to be a recurring named asset (a quick illustration, a one-off test render, a throwaway concept image) — save these to a **separate, simpler folder** from the reusable library (e.g. a project-level `images/` or `generated/` folder), not mixed in with `ad-assets/characters/` or similar. Keeps the reusable library from getting cluttered with things nobody will look up again by name.

If it's unclear whether something should be reusable or one-off, ask — the cost of guessing wrong is either a cluttered library or an asset nobody can find later to avoid regenerating it.

## Which auth path to use — check your surface BEFORE calling anything

**In Cowork, the plugin-bundled `mcp__atlascloud__*` tools will never work** (other than `atlas_get_model_info`/`atlas_search_docs`, which are read-only and auth-independent, and work regardless) — Atlas Cloud's MCP server is a local-process/stdio server with no remote/hosted equivalent, and that specific connector has no working way to configure a real key into it (ruled out by direct testing: read-only after install, no reinstall-time prompt). **But check first whether the user has set up `setup`'s Path B2** (the self-hosted `cloudflare-mcp-proxy` Worker, added as a separate custom connector) — if so, real working tools should be available under whatever name that connector's tools actually show up as; use those normally rather than falling back to curl. If no such connector is configured, go straight to direct `curl` calls (see `setup`'s Path B1 for the full pattern — reading the key from a `.env` file in the mounted project folder, since there's no persistent shell to export it in ahead of time):
```bash
export $(grep ATLASCLOUD_API_KEY .env | xargs)
curl -s -X POST "https://api.atlascloud.ai/api/v1/model/generateVideo" \
  -H "Authorization: Bearer $ATLASCLOUD_API_KEY" -H "Content-Type: application/json" \
  -d '{ ... }'
```
(swap `generateVideo` for `generateImage`/`generateAudio` as needed; poll `GET https://api.atlascloud.ai/api/v1/model/prediction/{id}`).

**In Claude Code CLI or Desktop**, try `mcp__atlascloud__*` tools normally. If one returns "Invalid or expired API key" despite a good key (verify via the same curl above, using your shell's already-exported `$ATLASCLOUD_API_KEY`): this is a known Claude Desktop bug (stale/mangled `.mcp.json` env-var expansion — see `setup`'s Path A for detail). Don't loop on app restarts — fall back to direct `curl` calls for the rest of the session and tell the user the MCP connection needs a genuinely fresh chat to recover.

## Fallback: Replicate when Atlas Cloud balance is insufficient

If `atlas_get_balance` shows too little balance for the estimated cost (cost-discipline step 1 above), or the generation call itself fails on an insufficient-credit/balance error, and `REPLICATE_API_TOKEN` is configured (see `setup`), fall back to Replicate instead of stopping the task:

1. Tell the user Atlas Cloud's balance is too low and that you're falling back to Replicate — it's a separate paid account with its own balance, so say so explicitly rather than silently swapping providers.
2. Find a comparable model on Replicate for the same asset type (image/video/audio) via the `mcp__replicate__*` tools (search/list) — don't hardcode a specific model id, since Replicate's catalog changes; match capability (e.g. reference-image-conditioned generation, TTS voice) to what the Atlas Cloud call needed.
3. Same cost discipline as Atlas Cloud applies: show the price confirmation block before generating, using Replicate's per-run pricing, and get explicit go-ahead — don't treat "we're already committed to generating this" as skipping the confirmation.
4. Submit and poll the same way — Replicate predictions are also async; poll until `succeeded`/`failed`.
5. If `REPLICATE_API_TOKEN` isn't configured, don't fall back silently or guess — tell the user Atlas Cloud's balance is too low and ask whether to enable Replicate (see `setup`'s Replicate section) or top up Atlas Cloud instead.

## Background rendering scripts (bash, not zsh)

If you background a polling loop, avoid the variable name `status` in `zsh -ic` scripts — it's a zsh read-only special variable and will fail with `read-only variable: status`. Use a different name (e.g. `st`). When polling multiple predictions in one loop, double- and triple-check that each result is written under the correct ID's filename — a scoping bug here (writing the wrong prediction's result to the wrong file) is easy to introduce silently and will make you report the wrong output to the user. Verify by re-checking `data.id` in the file matches the ID you intended before trusting it.

## Known model failure modes worth designing prompts around

- **Character/limb hallucination**: reference-to-video models can invent extra limbs (e.g. hands/arms on a character with none) especially during "gesture" instructions. If a character's design has no arms, say so explicitly and forbid it in the prompt ("NEITHER mascot has arms — do not draw any arm/hand/finger shape, ever"), and describe gestures as body lean/tilt instead of limb movement. Apply this to *every* character in the scene, not just the one that failed last time — the model will happily move the artifact to a different character. This can also reappear on a *later* render that previously came out clean (e.g. a validated 720p pass, then a 1080p resubmission with identical inputs) — check every new render, not just the first one.
- **No determinism across resubmissions**: there's no seed parameter, so resubmitting the exact same `reference_images`/`reference_audios`/`prompt` (even just to bump resolution) is a fresh independent generation, not a re-render of the same result at higher fidelity. Observed on one project: a 720p→1080p resubmission with identical inputs shifted the lip-sync timing window by ~0.15s *and* dropped an animated background detail (UI cards highlighting in sync with dialogue, present at 720p, absent at 1080p — the model regenerates the whole scene, not just upsamples it). Budget for a full re-verification pass (lip-sync alignment, key background/interaction details, limb check) on the final-resolution render, not just the validation one.
- **Partial lip-sync**: mouths can stop animating partway through a longer line even with correct audio-track mapping. Explicitly instruct sustained lip-sync for the *entire* duration of each audio track, not just "lip-sync this audio."
- **Background/text fidelity**: `reference-to-video` regenerates the whole frame rather than compositing a background layer — fine UI text/detail degrades noticeably at 720p. Bump to 1080p if legible on-screen text matters; note this doubles-ish the cost.
- **Multi-speaker audio**: if a scene has two speakers, pass each speaker's line as a *separate* `reference_audios` entry (don't merge into one track) — models given a single merged track will guess where the speaker change happens and often get it wrong. If you only have one pre-existing merged track to work with (rather than generating clean separate lines from scratch — see "Before generating video specifically" above, which is the better path when starting fresh), split it precisely using word-level transcription timestamps rather than guessing from silence gaps alone: silence-based splitting catches pauses but not necessarily *which* pause is the actual speaker change. Local transcription options, in order of preference:
  1. `pip install openai-whisper` — pure Python, works in both Claude Code CLI and Cowork's Linux sandbox.
  2. `brew install whisper-cpp` — faster, but Homebrew is macOS-native and likely unavailable in Cowork's Linux VM sandbox (unconfirmed either way by Anthropic's docs — assume it may fail there). Fine to use in a regular Claude Code CLI session on macOS.
- **Image-edit models anchor hard to the reference's existing composition** (seen on `google/nano-banana-pro/edit`): asking it to rearrange a reference image's layout (e.g. "turn this tall vertical stack into a horizontal lockup") is often just ignored — it extends/pads the background but leaves the original composition where it was. A vague instruction like "arrange horizontally" isn't enough. Give hard, quantified constraints instead (e.g. "the combined lockup must be no taller than 28% of canvas height, centered vertically, spanning roughly the middle 55% of canvas width") and still expect to need one retry with an even more explicit prompt before it complies.
- **"Transparent background" often isn't real alpha**: asking an image-edit model for a transparent background can produce a visible black/white checkerboard pattern baked into the actual RGB pixels — not a real alpha channel — even though the prompt was followed as asked. Always verify with `sips -g hasAlpha file.png` (or equivalent) before trusting a "transparent" result. Better workflow: don't ask the generation model for transparency at all — generate on a solid plain background color, then run a dedicated background-removal model (`youchuan/v8.1/remove-background`, $0.086/request) as a separate step. This matters especially when the foreground art contains black or white elements of its own (outlines, highlights) — a baked-in checkerboard's black/white squares get confused with matching-color linework by the removal pass and leave residue around edges, whereas a solid background color segments cleanly.
- **PROHIBITED_CONTENT false positives**: `google/nano-banana-pro/edit` can reject an innocuous prompt (e.g. simplifying a cute mascot logo into a flat icon, no sensitive content involved) with `no parts found for the request: PROHIBITED_CONTENT`. Don't try to diagnose which phrase triggered it — retry once with a shorter, simpler prompt; that alone has resolved it. Whether the failed attempt consumes credits wasn't confirmed — check balance before and after if it matters for the budget in play.
