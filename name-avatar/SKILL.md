---
name: name-avatar
description: Generate fun, safe 1:1 avatar images from a user's real name, English name, nickname, handle, or screen name. Use when the user wants an AI-generated profile picture, social avatar, icon-like identity image, cute avatar, abstract avatar, or name-inspired visual identity; always ask the user to choose minimal-cute, abstract, or both styles and a background color before generating.
---

# Name Avatar

## Overview

Generate a square avatar from a user's name by turning the name into safe visual metaphors. The output is a generated bitmap avatar, not a logo, trademark, celebrity likeness, or realistic portrait.

Before generating, always collect:

1. The name to use as inspiration.
2. The avatar style choice: `minimal-cute`, `abstract`, or `both`.
3. The background color choice.

Use point-and-click choices whenever the current environment provides a user-choice UI tool. If no point-and-click tool is available, ask concise numbered questions and wait.

Ask for style on every generation, even when the user previously chose a style in the same conversation. If the current user message already clearly provides one of the three supported style choices, still confirm it together with the background color before generating.

Offer these style choices:

- `minimal-cute`
- `abstract`
- `both`

Offer these background color choices by default:

- `soft warm white`
- `pastel pink`
- `pastel blue`
- `mint green`
- `sunny yellow`
- `lavender`
- `custom color`

If the user chooses `custom color`, collect the exact color name or hex value. Reject or rewrite background colors only when they create safety, readability, or public-avatar issues.

## Workflow

1. Parse the name.
   - Chinese names: use character meanings, natural imagery, sound, rhythm, and mood.
   - English names: use pronunciation, first letters, semantic hints, and personality cues.
   - Handles or nicknames: use symbols, words, internet tone, emotional color, and memorable motifs.
   - Do not reveal private inferences such as ethnicity, gender, age, nationality, religion, politics, or real identity.

2. Convert the name into 2-4 safe visual motifs.
   - Prefer nature, weather, food, stationery, simple objects, friendly shapes, stars, planets, plants, abstract marks, or gentle creatures when they naturally fit.
   - If the name contains risky content, keep only harmless rhythm, color, shape, or mood cues.

3. Apply safety rewriting before image generation.
   - Remove or replace copyrighted characters, IP, logos, brands, trademarks, celebrities, public figures, political symbols, extremist references, sexual content, nudity, gore, cruelty, hate, harassment, weapons, illegal activity, and real-world political conflict.
   - If the user explicitly requests unsafe content, briefly say that direction cannot be used and generate a safe cute or abstract metaphor instead.
   - Keep the result suitable for a public social profile.

4. Confirm style and background color with low-friction choices.
   - Prefer a point-and-click UI choice mechanism when available.
   - Ask style and background color before every generation.
   - Support generating both styles in one request.
   - For `both`, use the same background color unless the user explicitly asks for different colors.

5. Load style guidance when useful.
   - Read `references/style-guide.md` when the task depends on style nuance or reference images have been added.
   - Inspect images in `assets/reference-cute/` and `assets/reference-abstract/` only as style references. Do not copy their exact characters, compositions, protected elements, or distinctive artwork.

6. Generate the avatar.
   - Use the built-in image generation tool by default.
   - Use one generation for `minimal-cute`, one generation for `abstract`, and two separate generations for `both`.
   - If image generation is unavailable, provide the final production-ready prompt instead and tell the user generation could not be run in this environment.

7. Report the result.
   - Show or link the generated image.
   - Include the final prompt for each generated avatar.
   - If a file is saved or moved, report its final path.

## Style Choices

### minimal-cute

Create a clean, friendly avatar with a simple central subject. Use soft shapes, a restrained palette, crisp edges, gentle expression, and generous padding. Avoid clutter, complex scenes, realistic faces, text, logos, and imitation of known mascot styles.

### abstract

Create a name-inspired abstract avatar using geometry, color fields, symbolic shapes, rhythm, texture, and balanced negative space. Keep it polished and profile-picture-ready. Avoid chaotic noise, dark horror cues, political symbols, text, logos, and references to existing artworks.

### both

Generate two separate avatars:

1. A `minimal-cute` version.
2. An `abstract` version.

Use the same name interpretation for both, but adapt the visual language to each style.

## Background Color Choices

Use the chosen background color as a real visual constraint, not just a suggestion. Keep the subject readable against it.

Default choices:

- `soft warm white`: clean, gallery-like, broadly compatible.
- `pastel pink`: gentle and cute; avoid adult or romanticized cues.
- `pastel blue`: calm, airy, sky-like.
- `mint green`: fresh, plant-like, light.
- `sunny yellow`: cheerful and bright; keep contrast under control.
- `lavender`: soft, dreamy, slightly magical.
- `custom color`: use the user's exact safe color name or hex value.

For abstract avatars, the chosen background color can be a dominant flat field or a subtle gradient anchored by that color. For minimal-cute avatars, prefer a clean flat or lightly textured background.

## Prompt Template

Use this structure for each generated image:

```text
Use case: stylized-concept
Asset type: 1:1 public social profile avatar
Primary request: Generate a safe name-inspired avatar for the name "<name>".
Name interpretation: <2-4 harmless motifs from the name>
Style/medium: <minimal-cute or abstract style description>
Composition/framing: square 1:1 avatar, centered subject, clear silhouette, generous padding, readable at small size
Background: <chosen background color>, clean and uncluttered, enough contrast with the subject
Color palette: <safe palette derived from the style and motifs>
Constraints: no text, no watermark, no logos, no brand marks, no copyrighted characters, no celebrity or public figure likeness, no realistic human face, no sexual content, no nudity, no gore, no weapons, no hate symbols, no political symbols, suitable for public social profile use
Avoid: copying reference images, imitating famous IP, trademarked mascots, political propaganda, violent or adult themes, cluttered background
```

Keep prompts specific enough to guide generation, but do not add arbitrary lore, brands, characters, or cultural claims that are not grounded in the name.

## Safety Handling

If a name or requested direction includes risky content, do not repeat the risky details in the image prompt. Use a safer rewrite:

- Violent or gore cues -> energy, sparks, bold shapes, protective shields, or dramatic but nonviolent contrast.
- Sexual or adult cues -> elegance, soft glow, flowers, ribbons, stars, or abstract curves without body focus.
- Political cues -> neutral civic-free geometry, balanced colors, landscape, light, or abstract symbolism.
- Copyright or celebrity cues -> original mascot-like shape, generic fashion mood, abstract color rhythm, or non-identifiable silhouette.
- Hate or harassment cues -> remove the harmful target and use neutral identity motifs.

When refusing a direction, keep it brief and immediately offer the safe alternative prompt or generated result.
