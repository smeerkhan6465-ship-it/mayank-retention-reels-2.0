# <Topic> — image assets and generation prompts

Project folder: `<project>`

After creating the reel project, tell the user to save/copy every generated asset into this exact folder:
`<project>/assets/images_in/`. Processed runtime images go to `<project>/assets/img/` after verification.

For a 60–75 second reel, target 14–20 unique, topic-specific transparent PNG props and 3–4 distinct topic-matched
background plates. Scale sensibly for other durations and explain any adjustment. Use the bundled asset library
only when its item genuinely matches this topic. Never use the legacy chai demo props as generic filler.

## Asset inventory

| ID | Exact file name | Role / scene | Format and background | Dimensions / crop | Used in beat(s) | Source or generation |
|---|---|---|---|---|---|---|
| B1 | `B1_<scene>.jpg` | <topic-matched background plate> | JPEG, full background | 9:16, 1080×1920 minimum | <beats> | <generate / library> |
| P1 | `P1_<object>.png` | <hero physical object, isolated> | PNG with transparent background | square, 1024×1024 minimum | <beats> | <generate / library> |

## Prompt handoff

Give the user all required prompts in exactly one code block, one paragraph per image, with a blank line between
paragraphs. Include filenames and transparency requirements in every paragraph. Use exact filenames from the
inventory. Example structure:

```text
FILE: B1_<scene>.jpg | ROLE: full-frame background plate | BACKGROUND: keep the full scene; do not make transparent | SIZE: portrait 9:16, 1080x1920 minimum | PROMPT: Create a cinematic, photorealistic, topic-matched ... Keep the upper caption-safe area clear, no text, no labels, no watermark. Export as JPEG.

FILE: P1_<object>.png | ROLE: isolated hero prop | BACKGROUND: transparent alpha required; deliver a clean RGBA PNG | SIZE: square 1:1, 1024x1024 minimum | PROMPT: Create one detailed, realistic ... Entire object visible, centered, clean edges, no cast shadow outside the silhouette, no extra objects, no text, no logos, no watermark. Export as transparent PNG.
```

Prompts must be detailed enough to generate each item without guessing: specify subject, material, shape, state,
camera angle, crop, lighting, color palette, realistic detail, and exclusions. Name states separately and request
matching camera/framing when two versions need to align. For physical props that cannot be generated with
transparency, request a neutral flat background specifically for clean `cutout.py` processing and say that the
final runtime file must still be a transparent PNG. For plates, retain the background and use JPEG/WebP unless
transparency is genuinely required.

## Bundled assets checked and reused

| Role | Library path | Why it fits this subject |
|---|---|---|
| <role> | `<assets/library/...>` | <subject match> |

## Assets to create in code

| Asset / graphic | Method | Reason |
|---|---|---|
| <chart, diagram, transition, 3D object or animation> | <SVG/Pillow/Blender/other installed tool; GPU only if available> | <why code is the best fit> |

Use code-made vectors and motion graphics for charts, arrows, labels, indicators, transitions and abstract
diagrams. For realistic physical objects, anatomy, devices or UI cards, use detailed raster assets instead of
primitive geometry.
