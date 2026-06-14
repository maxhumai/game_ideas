---
name: stylize-gothic-storybook-photo
description: Edit or prompt-edit photos toward a moody hand-inked gothic storybook fantasy look. Use when a user asks to make a supplied photo more like Ari Gibson, Hollow Knight, hand-drawn bug-fantasy game art, dark fairytale concept art, inked cavern fantasy, or similar atmospheric illustrative styling; translate living-artist or franchise-style requests into a policy-compliant descriptive aesthetic rather than direct imitation.
---

# Stylize Gothic Storybook Photo

## Workflow

When the user supplies a photo and asks for this look, create an edited bitmap image. If no photo is available, ask for the source photo before generating.

If the user names a living artist, including Ari Gibson, do not put the artist name in the image-generation prompt and do not claim to copy the exact style. Briefly reframe the request as a descriptive direction: moody hand-inked gothic storybook fantasy with delicate linework, cavernous lighting, small heroic silhouettes, botanical decay, and ornate insect/fungal forms.

Use the available image editing tool directly. If the environment also has the `$imagegen` skill, use it for the image-generation workflow details.

## Prompt Recipe

Preserve the subject, pose, composition, and recognizable photo details unless the user asks for a stronger transformation. Default to a medium stylization pass.

Build prompts from these ingredients:

- Hand-inked contour lines, fine hatching, painted storybook texture.
- Low-key cavern light, cool teal-green shadows, soft amber or bone-white highlights.
- Gothic fairytale mood, quiet melancholy, delicate ornament, mysterious scale.
- Organic silhouettes: leaves, thorns, mushrooms, shells, masks, moth wings, beetle armor, or carved bone motifs when they fit the subject.
- Painterly background simplification, mist, layered depth, vignette, subtle bloom.
- Small brave figure energy rather than superhero proportions.

Avoid exact franchise characters, logos, named living artists, direct game-title style tags, and one-to-one replication of a recognizable protected design unless the user explicitly provides rights or asks to edit their own original asset.

## Ready Prompts

For a faithful photo edit:

```text
Transform the provided photo into a moody hand-inked gothic storybook fantasy illustration. Preserve the subject identity, pose, framing, and key facial or object details. Add delicate ink contour lines, subtle hatching, painterly texture, cool cavern shadows, soft bone-white highlights, organic botanical and insect-inspired ornament where natural, and a quiet melancholic fairytale atmosphere. Keep it elegant, readable, and not cartoonishly exaggerated.
```

For a stronger concept-art pass:

```text
Restyle the provided photo as atmospheric gothic storybook game concept art. Keep the main subject recognizable, but simplify the scene into layered painterly shapes with fine ink linework, misty cavern lighting, cool green-blue shadows, warm lantern accents, ornate natural motifs, and a sense of small-scale mystery and bravery. Do not copy any specific artist, franchise character, logo, or protected design.
```

For a subtle pass:

```text
Apply a subtle gothic storybook illustration treatment to the provided photo while keeping it mostly photographic. Add restrained inked edges, soft painted shadows, a muted cool palette, faint organic ornament, and gentle cinematic glow. Preserve realism, expression, and composition.
```

## User Response

If the user asked for an artist by name, say the edited image is using a descriptive gothic storybook fantasy direction, not a direct copy of that artist.

Keep the response short and show the generated image when available.
