---
name: viral-video-remake
description: Watch a viral or competitor TikTok/Reels/Shorts video, dissect its hook/structure/pacing/captions, and remake it starring the user's own product in the same style — then produce the finished video with the Higgsfield MCP. Trigger this whenever the user shares a video link or clip and asks to "remake", "recreate", "clone the style of", "make one like", "do a version of", or "turn this into an ad for my product/brand" using that video. Also trigger for "dissect this ad and redo it for [product]" or "why did this go viral, make me one like it." Always drive all the way to a finished, rendered video via Higgsfield — don't stop at a script.
---

# Viral Video Remake

Turn someone else's viral ad into the user's own ad: same hook, same beats, same pacing and camera style, new product. The engine for this is Higgsfield's Marketing Studio **ad_reference** feature, which was built for exactly this (watch a reference video + a product, produce a new concept), backed up by `video_analysis_create` for a scene-by-scene read and `virality_predictor` for judging what's actually working. Don't hand-roll a weaker version of this pipeline — use the real tools in the order below.

## Pipeline at a glance

1. **Gather inputs** — the source video, the product, and how faithful vs. adapted the remake should be.
2. **Watch & dissect** — `video_analysis_create` (scene-by-scene) and/or Marketing Studio `ad_reference` (concept-level) turn raw video into a structured read.
3. **Sanity-check virality** — `virality_predictor` on the source (and later the remake) explains *why* it works, so the remake keeps what matters.
4. **Adapt the concept** — rewrite the dissected beats for the user's product, pulling hook/script/caption phrasing from this repo's `AI_UGC_Ad_Kit_ALL_IN_ONE_PHONE_FRIENDLY.pdf` when the user wants proven copy rather than a literal translation.
5. **Chunk to ≤15s segments** — anything longer gets split along beat boundaries into 15-second-max pieces, produced and captioned individually.
6. **Produce** — `generate_video` (Marketing Studio) for the automatic path, or `generate_image` + `motion_control` + `generate_audio`/`create_voice` shot-by-shot for the manual path, then stitch the segments together.
7. **Deliver** — send the rendered video, and offer the dissection + adapted script as a reference doc.

Before building anything by hand, call `mcp__Higgsfield__get_workflow_instructions` with no argument — Higgsfield's bundled workflow catalog changes over time, and if a purpose-built workflow already covers this (e.g. an ad-remake or competitor-ad workflow), load and follow it instead of the manual steps below.

## Step 0 — Gather inputs

Ask only for what's missing:
- **Source video**: a file the user can attach in chat, or a YouTube URL. TikTok/Reels/Shorts links can't be ingested directly by every tool (see caveat below) — if the user only has a platform link and the automatic `ad_reference` path needs it, ask them to save/download the clip and attach it in chat.
- **Product**: what they're advertising. If they have product photos, those become a Marketing Studio "product". If they only have a store URL, Marketing Studio can fetch it directly.
- **Fidelity**: do they want a near shot-for-shot recreation (same cuts, same camera moves, same caption timing) or a looser "same vibe" remake? This changes whether you lean on the automatic `ad_reference` pipeline or the manual shot-by-shot path (Step 5b).
- **Recurring on-camera talent**: if the remake needs a creator/avatar on screen, check whether the user already has one saved (`show_characters(action='list', status='ready')` and `show_reference_elements(action='list')`) before assuming you need to create one — see "Characters" below.

Don't ask about things you can infer (aspect ratio, platform — assume vertical 9:16 unless the source is clearly horizontal).

## Step 1 — Watch & dissect

There are two complementary ways to "watch" the source video — use both when the remake needs to be faithful, either alone when speed matters more:

**A. Scene-by-scene analysis (`video_analysis_create`)**
- Pass `youtube_url` directly if the source is a YouTube link. For anything else, get it into Higgsfield storage first via `media_upload_widget` (user has a local/Apps UI file), `media_upload` (you have the bytes, e.g. downloaded it yourself), or `media_import_url` (a direct https media URL) — then pass the resulting `video_input_id`.
- Poll `video_analysis_status` every 30-60s until `status='completed'` (typically 3-5 min). This returns a scene-by-scene breakdown: shots, pacing, on-screen text, dialogue/VO.
- Warn the user up front that longer videos get less reliable scene analysis — this works best on short clips (which most viral UGC ads are).

**B. Direct viewing** — if you have the video or key frames as local image files, use the Read tool to actually look at a handful of representative frames (hook frame, product-reveal frame, CTA frame). This catches things scene analysis can miss: framing, lighting, on-screen text style/font, product placement, talent expression.

Turn what you learn into a short **dissection**, written out before you move on:
- **Hook** (first 1-3s): what's said/shown, why it stops the scroll.
- **Structure**: the beats in order (e.g. hook → problem → demo → proof → CTA) with rough timing.
- **Visual style**: shot types, camera movement, cuts-per-second, lighting/setting.
- **Captions/on-screen text**: style, timing, wording patterns.
- **Audio**: voiceover tone, music, sound effects.
- **CTA**: exact wording and placement.

## Step 2 — Sanity-check virality (optional but cheap)

Run `virality_predictor` (action `create`, `medias: [{role: 'video', id: <confirmed media_id or job_id>}]`) on the source video. Its hook-strength/retention/attention read tells you which parts of the dissection in Step 1 are load-bearing (keep these exactly) versus incidental (safe to change). Re-run it later on the finished remake to confirm the adaptation didn't lose what made the original work.

## Step 3 — Adapt the concept to the product

Rewrite the dissection beat-by-beat for the user's product, keeping the timing and structure but swapping the substance:
- Replace the problem/solution framing, demo, and proof with the user's product's actual value prop.
- Keep hook *timing and mechanism* (e.g. "pattern interrupt question in first 2s") but write new hook *copy* for the product.
- If the user wants punchy, proven copy rather than a bespoke rewrite, pull hooks/scripts/captions from `AI_UGC_Ad_Kit_ALL_IN_ONE_PHONE_FRIENDLY.pdf` (bundled in this repo) that match the dissected hook style/category, and slot them into the new beat sheet instead of writing from scratch.
- Output a short shot list: for each beat, what's on screen, what's said, what caption appears, and roughly how long it runs.

Show this adapted script to the user before generating anything if the remake is meant to be faithful/high-stakes (paid ad spend) — cheap to fix a beat sheet, expensive to regenerate video.

## Step 4 — Chunk anything longer than 15 seconds

No single generated clip in the final video should run longer than 15 seconds. If the Step 3 beat sheet adds up to more than 15s (most remade UGC ads will), split it into a sequence of ≤15s segments *before* producing anything:

- Group beats into segments along beat boundaries — never split a segment mid-sentence or mid-cut. A segment can be shorter than 15s if that's where the beat naturally ends; don't pad it out just to hit the ceiling.
- This isn't just a stylistic choice — most Higgsfield video models cap out well under 15s for a single generation anyway (check with `models_explore` for the chosen model's max `duration`), so segmenting is required for anything but the shortest remakes.
- Produce each segment independently (Step 5), with its own caption/on-screen text timed to that segment only.
- Once every segment is produced, stitch them in order into one continuous final video and burn in the per-segment captions/on-screen text at that point — the Adobe MCP's `video_create_quick_cut`/`video_render` tools handle concatenation plus caption/text overlay. Higgsfield's own per-clip tools generate individual clips but don't stitch a multi-clip sequence together (Shorts Studio's `shorts_studio_create` is the one exception, but it *restyles* a single source video rather than assembling authored segments, so it doesn't apply here).
- Exception: if the Step 5a automatic Marketing Studio path renders the whole ad in one `generate_video` job, check the returned duration before assuming you need to chunk manually — only fall back to manual segmenting + stitching if that single job would need to exceed 15s or the model's own max duration.

## Step 5 — Produce with Higgsfield

**5a. Automatic path — Marketing Studio ad_reference (default, fastest to a finished ad)**

This is Higgsfield's own version of this exact workflow — it takes a reference video *and* a product and produces a new ad concept, then renders it. Prefer this unless the user needs shot-level manual control.

1. Set up the product: `show_marketing_studio(action='create', type='product', medias=[...])` from uploaded photos, or `show_marketing_studio(action='fetch', url=<store/product URL>, type='product')`. If there's no single physical SKU (e.g. an app or site), use `type='webproduct'` instead.
2. Get the source video uploaded in chat (as an attachment) so you have its `video_input_id` — the ad_reference path does **not** accept TikTok/Instagram/YouTube/https links directly; if the user only has a link, ask them to download and attach the file first.
3. Create the ad reference: `show_marketing_studio(action='create', type='ad_reference', video_input_id=<id>, product_ids=[<product id>])`. Higgsfield analyzes the reference video against the product and produces a concept (`edited_concept_text`/`edited_concept_json`).
4. Poll with `action='get'` until the ad_reference is `completed`. Review the generated concept against your Step 3 adaptation — if you want it closer to your beat sheet, `action='update'` with your own `edited_concept_text`/`edited_concept_json` (only allowed once status is `completed` or `failed`).
5. Generate the video: `generate_video` with `model: 'marketing_studio_video'`, referencing the product/ad reference (check `show_marketing_studio(action='presets')` for available Marketing Studio video presets/modes first). Use `get_cost: true` first if the user is credit-conscious.

**5b. Manual path — shot-by-shot recreation (when fidelity matters more than speed)**

Build the remake beat-by-beat from your Step 3 shot list:
- **Visuals per beat**: `generate_image` with `model: 'marketing_studio_image'` for product/commercial shots, or a saved/new character (see "Characters — save and reuse across remakes" below) if a consistent on-camera creator/avatar is needed across beats.
- **Match the original's camera movement**: `motion_control` — pass the new product/creator still as `image_id` and the original clip (or the matching segment of it) as `motion_video_id` to puppeteer the same camera move/motion onto the new visual.
- **Full video beats**: `generate_video` with `model: 'kling3_0'`/`kling3_0_turbo`/`seedance_2_0` per `models_explore(action='recommend', ...)` guidance for the shot's needs (identity consistency vs. speed vs. multi-shot/audio).
- **Voiceover**: `generate_audio` (`seed_audio`, or `create_voice` first if the user wants a specific/cloned voice) matching the dissected tone.
- **Captions**: burn in or hand off the caption text/timing from Step 3 — check whether the chosen video model supports on-screen text natively before assuming you need to composite it separately.
- Each beat you produce here is itself one of the ≤15s segments from Step 4 — stitch them per Step 4's assembly instructions once all segments are done.

Either path: always call `get_cost: true` before a real generation if the user cares about credits, and if a `recovery_tool` is ever returned by a Higgsfield call, call it immediately rather than asking first.

### Characters — save and reuse across remakes

If the remake casts a recurring on-camera creator (or any recurring non-product subject), don't regenerate it from scratch each time — Higgsfield can save it once and reuse it across this remake and every future one.

1. **Check for an existing one first**: `show_characters(action='list', status='ready')` for trained Souls, and `show_reference_elements(action='list')` for saved Elements. If the user already has a saved character that fits, reuse it instead of creating a new one.
2. **If creating a new one, pick the right mechanism** — the two aren't interchangeable, so ask the user rather than guessing when it's ambiguous (e.g. "make an avatar of me" with no other signal):
   - **Soul** (`show_characters(action='train', name=..., images=[...])`) — one specific person, identity-faithful, from 5-20 reference photos. Takes ~10 min (non-blocking; poll with `action='status'`). Once trained, reuse it via `generate_image`/`generate_video` with `model: 'soul_2'` (or `soul_cinema_studio`) plus the returned `soul_id` — but it only works with those two models. Choose this when the user explicitly asks to "train" a character/digital twin, or supplies 5+ photos of one person.
   - **Element** (`show_reference_elements(action='create', medias=[...])`) — instant, works from as little as one reference image, and supports multiple subjects in a single generation (embed each as `<<<element_id>>>` inside the prompt, e.g. `"<<<A>>> handing coffee to <<<B>>>"`). Works across a much wider model set (`nano_banana_2`, `nano_banana_flash`, `gpt_image_2`, `seedream_v4_5`, `seedream_v5_lite`, `cinematic_studio_2_5`, `kling3_0`, `seedance_2_0`, and more). Choose this whenever more than one character/subject needs to appear together, the subject isn't a person (mascot, prop, environment), or only a single reference image exists.
3. **Multiple characters in one shot** (e.g. a duo unboxing video, a creator handing the product to a friend) must go through Elements — Soul supports only one `soul_id` per generation.
4. Saved characters persist in the workspace. Tell the user once a character is created that it's now reusable — for this remake's remaining beats, for future viral-video-remake runs, and for any other Higgsfield generation — so they don't re-upload reference photos next time.

## Step 6 — Validate & deliver

- Optionally run `virality_predictor` again on the finished remake and compare to the source's read from Step 2 — flag anything that dropped in hook strength.
- Deliver the finished video file to the user along with the Step 1 dissection and Step 3 adapted script as a short reference doc, so they can see what was kept vs. changed and reuse the script elsewhere (captions, product page, etc.).

## Notes

- This repo's `AI_UGC_Ad_Kit_ALL_IN_ONE_PHONE_FRIENDLY.pdf` is a bank of 300 hooks/scripts/captions/prompts for TikTok Shop, Shopify, Reels, and Shorts — treat it as a copy reference for Step 3, not something to follow mechanically. Match dissected hook *category* (question, shock stat, relatable complaint, etc.) to a hook from the bank in the same category.
- Never fabricate a `video_input_id`/`media_id`/UUID — always get it from an actual `media_upload`/`media_import_url`/`media_confirm`/`media_upload_widget` call or a prior job.
- If the user hasn't said which product, don't guess — ask, since the whole point of the skill is swapping in *their* product.
