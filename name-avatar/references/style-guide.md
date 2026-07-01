# Name Avatar Style Guide

Use this guide when generating avatars with `$name-avatar`, especially after reference images have been added to `assets/reference-cute/` or `assets/reference-abstract/`.

## Reference Image Policy

- Use reference images for high-level style signals only: palette, line quality, shape language, density, mood, and composition habits.
- Do not copy exact characters, poses, layouts, protected IP, logos, signatures, or distinctive artwork.
- If a reference image appears to contain copyrighted characters, celebrity likenesses, political symbols, adult content, or violent content, ignore those elements and extract only safe generic traits such as "rounded shapes" or "bold color blocks".

## Minimal-Cute Direction

This skill's current minimal-cute style is best described as **cozy diary doodle avatar**: a soft everyday object, pet, plant, food, or tiny scene drawn like a hand journal illustration with colored marker or crayon texture.

Target qualities:

- A warm everyday subject derived from the name: food, fruit, flower, pet, plate, pot, bun, cloud, plant, vase, small scene, or gentle hybrid object.
- Hand journal feeling: colored marker, crayon, colored pencil, or soft paper grain.
- Friendly imperfect lines, not industrial vector smoothness.
- Clear central subject with generous margin, readable as a small social avatar.
- A soft, cozy, daily-life mood. Cute should come from warmth and hand-drawn imperfection, not oversized commercial mascot features.
- Balanced palette with 3-6 gentle colors.
- User-selected background color applied as a flat or paper-like field. Prefer solid or lightly textured backgrounds; avoid visible gradients unless the user asks.
- Optional frame feeling: a hand-drawn rectangular frame, oval frame, plate, vase, pot, label, cloud outline, or simple negative-space composition. Do not force a frame when the subject works better as a centered object.

Name-to-image rules:

- Turn the name into one cozy small object or tiny scene, not a literal logo.
- Prefer daily-life metaphors: "花卷" can become a soft spiral bun, "野生" can become sprouts and little flowers, "岚" can become a cloud-mist postcard, "锅" can become a harmless cooking-pot doodle.
- Keep the story small: one subject plus 1-2 gentle supporting details is enough.
- Allow subtle faces, but keep them simple and understated. Avoid making every result a full mascot character.
- Do not use readable words, labels, calligraphy, or name text in the avatar, even when source references include hand lettering.

Color and background rules:

- Background must follow the user's chosen color.
- Prefer soft color fields: white, rice-white, light purple, lavender, mint green, pastel blue, pastel pink, sunny yellow, or a safe custom color.
- Use color like hand-drawn stationery: red, green, blue, pink, orange, pale purple, cream, and soft yellow work well.
- Favor flat fills and paper grain over volume, shadows, glossy highlights, or watercolor realism.
- Use colored outlines freely; cute style does not require black outlines.

Avoid:

- Copying famous mascot styles.
- Realistic faces or identifiable people.
- Busy scenes, dense props, hard-to-read mini details.
- Text, watermarks, logos, brand marks.
- Sanrio-like, Disney-like, anime, glossy sticker, polished vector, 3D, realistic product photo, or refined commercial illustration.
- Making every avatar a full character with a face and body when a cozy object or still-life would fit better.
- Copying the exact source or generated reference images; use them only for style calibration.

Prompt emphasis that usually improves results:

```text
cozy diary doodle avatar, hand-drawn colored marker and crayon texture, gentle imperfect lines, paper grain, simple everyday object or tiny scene, generous empty space, flat solid <background color> background, no gradient, no shadow, no readable text, not polished vector art, not anime, not 3D, not a commercial mascot
```

## Confirmed Minimal-Cute References

Generated samples accepted as directionally correct and stored in `assets/reference-cute/`:

- `huajuan-daren-purple.png`: soft spiral bun character on purple.
- `yesheng-zhenni-mint.png`: sprout-like friendly creature on mint green.
- `lanhua-ganzi-rice-white.png`: tofu-and-orchid still-life on rice-white.
- `zheng-shenme-lan-lavender.png`: cloud-mist diary scene on lavender.
- `ju-yizhi-guo-light-blue.png`: playful raised cooking-pot doodle on light blue.

Local-only source inspiration images may exist as `source-*.jpg`; do not include them in public repositories unless publishing rights are confirmed. If present, use them only to calibrate broad traits such as colored marker texture, loose framing, diary still-life composition, and warm daily-life mood.

## Abstract Direction

This skill's current abstract style is best described as **naive doodle abstract avatar**: a name-inspired object or character reduced to rough black marker lines, awkward proportions, sparse color, and deadpan humor.

Target qualities:

- One strange central subject derived from the name: a bun, blob, slab, cloud, creature, object, or hybrid form.
- Thick black hand-drawn outlines with visible wobble, uneven pressure, and imperfect curves.
- Awkward proportions: long arms, odd legs, lopsided bodies, off-center details, or slightly wrong anatomy.
- Sparse facial logic: dot eyes, tiny round mouth, simple brows, or no face at all.
- Large empty space and a simple square avatar composition.
- Mostly white or pale body fill, with 1-3 flat accent colors.
- User-selected background color as a flat solid field whenever possible; avoid gradients unless the user explicitly asks for them.
- A mood of weird, naive, deadpan, lightly absurd humor. It should feel memorable, not polished.

Name-to-image rules:

- Extract 2-4 harmless motifs from the name, then merge them into one simple doodle subject.
- Prefer metaphor over literal realism. For example, "岚" can become a mist blob instead of a mountain painting.
- Let the object be a little wrong: a tofu slab can have orchid antennae, a bun can become a tiny authority figure, a name can become a wandering blob.
- Keep any story extremely small: one gesture, one prop, or one floating accent is enough.

Color and background rules:

- Background must follow the user's chosen color.
- Prefer flat solid backgrounds: white, rice-white, mint green, lavender, pastel blue, pastel pink, sunny yellow, or a safe custom color.
- Keep the main body high-contrast against the background.
- Use color as a memory cue, not as rendering: no realistic light, no airbrushed shading, no material highlights.
- Limit accent colors to simple red, yellow, blue, green, gray, or muted purple unless the user asks otherwise.

Avoid:

- Chaotic noise or illegible visual clutter.
- Political flags, campaign symbols, extremist marks, or protest imagery.
- Horror, gore, weapons, explicit bodies, or threatening scenes.
- Direct imitation of known album covers, posters, characters, or artist signatures.
- Polished vector logos, clean mascot design, glossy stickers, anime, 3D renderings, realistic portraits, realistic food photos, or refined editorial illustration.
- Over-explaining the name with text, labels, letters, readable symbols, or calligraphy.
- Copying the exact generated reference images; use them only for style calibration.

Prompt emphasis that usually improves results:

```text
naive doodle abstract avatar, thick uneven black marker outline, intentionally clumsy hand-drawn shape, awkward childlike proportions, sparse flat color, large empty space, flat solid <background color> background, no gradient, no shadow, no text, not polished, not logo-like, not anime, not 3D
```

## Confirmed Abstract References

The following generated samples were accepted as directionally correct and are stored in `assets/reference-abstract/`:

- `huajuan-daren-white.png`: flower-roll bun as an odd dignified character on white.
- `yesheng-zhenni-mint.png`: wild friendly blob character on mint green.
- `lanhua-ganzi-rice-white.png`: tofu-slab and orchid hybrid on rice-white.
- `zheng-shenme-lan-lavender.png`: confused mist-cloud character on lavender.

## Updating This Guide After Images Are Added

When the user provides reference images:

1. Sort cute references into `assets/reference-cute/` and abstract references into `assets/reference-abstract/`.
2. Inspect the images and summarize only safe reusable style traits.
3. Add short bullets under the relevant style section for palette, shapes, composition, texture, and forbidden copy risks.
4. Keep this guide concise; do not describe every image individually unless a distinction materially changes generation.
