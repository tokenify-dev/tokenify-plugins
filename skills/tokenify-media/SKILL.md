---
name: tokenify-media
description: "Generate images or video with the connected Tokenify tools and save the files into the project. Use when the user asks for an image, illustration, hero or social image, icon, product photo, video, clip or ad and the tokenify MCP tools are available. Always quotes the price first and asks before anything at or above the project's confirmation amount."
---

# Tokenify media

Tokenify's MCP tools generate images and video and bill the connected project's
balance. Spending is the user's money: quote first, follow the confirmation rule,
and never go beyond what the user agreed to.

## 1. Pick a model

- Call `list_models` (filter with `kind: "image"` or `kind: "video"`, or `query`).
  Use only ids it returns; never guess one.
- Match the model to the job:
  - Drafts and quick looks: a cheaper or faster model.
  - Final assets: the model the user asks for, or the higher-quality one in the family.
  - Not in a hurry: the MiniMax H3 Economy models cost less, but take about
    1.5–3 minutes for a 5-second clip.
- Use only sizes, resolutions and durations the model lists.

## 2. Quote, then confirm

1. Call `estimate_cost` with exactly the arguments you will send to the generate call.
2. Tell the user the price in USD. For a video with an uploaded reference video, also
   give `likely_usd`, the expected charge; `usd` is the most it can cost.
3. If `needs_confirmation` is true, ask the user and wait for a yes.
4. Pass the agreed price as `max_cost_usd` on the generate call. A call that would
   cost more is refused, with the price, and nothing is charged.
5. For several outputs (variants, a series), quote the total before starting.

## 3. Generate

- **Images:** `generate_image` with `model`, `prompt`, optional `size` and `n` (1–4).
  It returns URLs.
- **Video:** `generate_video` with `model`, `prompt`, `duration`, `resolution`, and
  `ratio` (`16:9` for a site, `9:16` for Shorts, Reels or TikTok, `1:1` for a feed).
  It returns a `job_id`. Poll `get_job` with `wait_seconds` until the status is
  `succeeded` or `failed`.
- **First frame or reference?**
  - `image_url` makes the image the first frame.
  - `reference_image_urls`, `reference_video_urls` and `reference_audio_urls` guide
    the subject, style, motion or sound. They don't fix the first frame.
  - Don't send `image_url` together with references.
  - `list_models` shows how many reference images each model takes and how many are
    free.
- **Audio:** `list_models` says whether a model's clips carry sound and whether it
  can be turned off (`audio_can_be_turned_off`). Where it can, `generate_audio: false`
  gives a silent clip.

## 4. Local files as inputs

- **A small image (up to 2 MB):** send it to `upload_file` as base64.
- **A larger image, or any video or audio:** call `create_upload` with the filename and
  its exact size (`wc -c < file`). Run the curl command it returns in the shell; the
  file never passes through the conversation. Then use the returned `url` where
  `pass_as` says.

## 5. Save into the project

- Download every result with `curl -fsSL -o <path> <url>` into the project. Use the
  project's usual asset folder (`public/`, `assets/`, `static/`) and a descriptive
  filename.
- Result links expire after 7 days, so always save the files.
- Tell the user where each file is and what it cost (the charge in the tool result).

## 6. Balance

- `get_balance` shows the balance, today's agent spend and this connection's limits.
- If the balance is too low, `top_up` returns a payment link for the user. The user
  pays in the browser; never try to pay or enter card details yourself.

## Don't

- Retry a failed job blindly. Read the error: it says what to change, and a failed
  job costs nothing.
- Raise `max_cost_usd` above what the user agreed to.
- Switch to another provider or model the user didn't choose without asking.
