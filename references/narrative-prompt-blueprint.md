# Narrative Prompt Blueprint and Remix Rules

Use this guide during Phase 3 to turn visual strategy into cohesive, natural narrative prompts instead of comma-separated keyword soup.

## 1. Content Remix and Pattern Match Step

Before writing a visual prompt:
1. Identify the **source signal** (campaign goal, post hook, or user-attached reference image/past post).
2. Extract the **composition pattern** (archetype, framing, light mood, spacing ratio, focal balance) without copying another brand's logo, copy, or signature identity.
3. **Tailor to the brand**: Lock in the user's real logo placement, exact brand hex codes, product appearance, target platform aspect ratio, and local cultural context.

## 2. Reference-Image Awareness Rules

When the user supplies reference images (logo PNG, product photo, packaging shot, or past post):
- State each reference image's exact role explicitly in the prompt (for example, "Use the attached logo PNG in the top-right corner without recoloring, cropping, or distorting proportions").
- Lock product geometry, packaging colors, and labels to the reference photo when creating commercial or lifestyle variations.
- Never assume an unattached asset exists; use clear visual descriptions only when no photo was provided.

## 3. Cohesive Narrative Prompt Structure

Write 1 to 2 tight, flowing paragraphs (no tag-spam lists) moving through these six beats in order:

1. **Archetype, Subject, and One Idea**: Open with the style module, framing, and single hero subject performing the clear visual idea.
2. **Setting and Cultural Context**: Describe the believable surface, environment, and subtle props suited to the audience (including local context when relevant).
3. **Composition, Focal Hierarchy, and Negative Space**: State what the eye reads first, second, and third, and protect the target negative space for clean UI clearance, logo placement, or minimal text.
4. **Color Roles and Accessibility**: Assign exact hex codes to `background`, `primary`, and `accent` roles with clear luminance contrast and colorblind-safe separation (shape, label, or brightness).
5. **Lighting, Camera, Lens, and Texture**: Specify natural or studio lighting direction, shadow softness, focal length, depth of field, and realistic surface or subtle film-grain cues.
6. **Typography, Logo, and Anti-Pattern Guards**: Specify minimal legible text (keeping Sinhala text out of generated pixels when distortion risk is high), exact logo rule, aspect ratio, and concise exclusions (no watermarks, no distorted hands or labels, no clutter, no extra logos).

## 4. Compact Prompt Metadata Template

Include this block directly above or below every narrative prompt:

```yaml
archetype: [Editorial | Minimalist | Commercial Product | Lifestyle | Infographic / Bento | Campaign Poster]
one_idea: [Single visual takeaway in one sentence]
focal_order: [1st -> 2nd -> 3rd]
negative_space: [Target percentage and placement, e.g., 35% upper-left and top margin]
lighting_camera: [Light direction, lens/depth, texture or graphic plane]
color_roles:
  background: "[#HEX] ([mood/readability role])"
  primary: "[#HEX] ([focal/brand role])"
  accent: "[#HEX] ([sparing highlight/CTA role])"
reference_assets: [Attached filenames or "None provided"]
anti_patterns: [Key exclusions for this specific slot]
aspect_ratio: [4:5 | 1:1 | 9:16 | 16:9 | 1.91:1]
```

## 5. Quick Anti-Pattern Checklist

- Replace keyword soup (`4k, photorealistic, trending, masterpiece, ultra detailed`) with concrete light, lens, material, and composition choices.
- Never place two competing hero messages in one frame.
- Never allow overlaid text on busy textures or low-contrast backgrounds.
- Never invent unverified prices, review stars, discount badges, or fake award seals inside the graphic.
- Never alter or recolor the user's attached logo without explicit permission.
