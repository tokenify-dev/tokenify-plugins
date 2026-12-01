---
name: product-shot
description: "Make images for the user's own product or website with Tokenify: landing-page hero, social/OG card, app icon, product photo on a clean background, or the product placed in a lifestyle scene. Use when the user needs marketing or product images for something they are building."
---

# Product and site images

Use the `tokenify-media` workflow (pick a model, quote, confirm, generate, save).
This skill adds what to make and how to prompt it.

## Pick the shot

| Need | Size to request | Notes |
|---|---|---|
| Landing-page hero | `1536x1024` (landscape) | Leave clear space on one side for the headline, and say which side in the prompt |
| Social / OG card (1200×630) | `1536x1024`, then crop | If `magick` or `convert` is available, crop and resize to 1200×630; otherwise give the user the landscape image and say it needs a crop |
| App icon | `1024x1024` | One bold subject, flat background, no text, high contrast, readable at small sizes |
| Product on white | `2048x2048` | Clean studio light, soft shadow, nothing else in frame |
| Product in a scene | `1536x1024` or `1024x1536` | Start from the user's own product photo (see below) |

Use the Seedream 5.0 models: Flash for drafts, Pro for finals. Check the sizes each
model lists before you send one.

## Use the real product

If the user has a photo of the product, use it as an input image, so the product
looks like itself and is not invented.

1. Upload it with `upload_file` (2 MB or less) or `create_upload`.
2. Pass the URL in `input_image_urls`.
3. Prompt for the change: "place this exact product on a marble kitchen counter,
   morning window light; keep the label and shape unchanged".

## Prompt pattern

`<subject>, <setting>, <light>, <camera/composition>, <style>, <what to leave out>`

For example: "a white ceramic pour-over coffee set on a light oak table, soft morning
window light from the left, 35mm, shallow depth of field, clean editorial product
photography, empty space on the right for a headline, no text, no logos".

## Finish

- Make 2–4 variants for heroes and icons (`n` up to 4; quote the total first), then let
  the user pick.
- Save to the project, for example `public/images/hero.jpg`, `public/og.png` or
  `public/icon-1024.png`.
- If the user asks, wire the files in: `<img>` tags, `og:image` meta, or the app
  icon config. Keep alt text descriptive.
- Don't put real people's faces or other brands' logos in an image unless the user
  owns the rights.
