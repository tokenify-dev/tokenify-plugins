---
name: video-ad
description: "Make a short product video, ad, teaser or demo clip (about 5–15 seconds) with Tokenify: vertical 9:16 for Shorts, Reels or TikTok, 16:9 for a website hero, 1:1 for a feed. Use when the user wants a promo or ad video for their product or app."
---

# Short video ads

Use the `tokenify-media` workflow (pick a model, quote, confirm, generate, save).
Video usually costs more than images, so many clips need the user's confirmation.

## 1. Agree the brief in one message

Product; audience; the hook in the first 2 seconds; the format (9:16, 16:9 or 1:1);
the length; sound or silent. Propose a brief and ask the user to confirm or adjust
it before you quote.

## 2. Choose model and settings

| Goal | Suggestion |
|---|---|
| Cheap draft to check the idea | Seedance 2.0 Mini at 480p, or MiniMax H3 Economy (cheaper, but slower) |
| Final for social | Seedance 2.5 or MiniMax H3 at 720p/768p |
| Best quality | The top model in the family the user prefers, at its highest listed resolution |
| Long takes (up to 30 s) or 4K | WAND Vega 1.5 (Pro for demanding motion, Lite to keep the price down) |
| One continuous take up to 45 s, or editing / extending a clip you already have | HappyWan (Prime is faster; a 45 s 1080p clip can take ~40 minutes, so tell the user and poll with `get_job`) |

- Check the durations and resolutions each model lists with `list_models`.
- The price is per second and depends on the resolution, so quote before choosing
  15 seconds.

## 3. Keep the product on-brand

- If the user has a product photo or logo render, upload it (`upload_file` or
  `create_upload`).
- Pass it as `reference_image_urls` on a model that takes references. This keeps the
  product's look while the scene moves.
- Use `image_url` instead when the user wants the clip to start on that exact frame.
- Don't send both.
- A clip the user already has can steer the motion: pass it as `reference_video_urls`.
  It is billed by its own length, and `estimate_cost` shows that.

## 4. Prompt pattern

`<shot type> of <subject> <action>, <setting>, <camera move>, <light>, <style>, <sound>`

For example: "close-up of a matte black wireless earbud case opening on a desk, the
earbuds rising slightly, slow dolly-in, warm evening light, crisp commercial look,
soft click and a short upbeat synth sting".

- Write one shot per clip. For a multi-shot ad, make 2–3 clips and tell the user how
  to cut them together, or join them with `ffmpeg` if it is available.
- Don't ask the model to render readable on-screen text. Add titles and calls to
  action in editing.

## 5. Deliver

- Save to the project, for example `public/videos/ad-9x16.mp4`.
- If it is for a site, offer an HTML snippet:
  `<video src="/videos/hero.mp4" autoplay muted loop playsinline></video>`.
- Report each clip's charge and the total.
- Don't use real people's likeness, celebrity voices or other brands' marks unless the
  user owns the rights.
