---
name: run-social-media-campaign
description: Analyzes any business, reads optional brand voice profiles, runs a multi-turn discovery interview, builds marketing plans with optional Content Matrix ideation, repurposes existing assets across platforms, generates framework-backed captions, hook variants, pinned comments, carousel and video scripts, post scores, narrative image prompts, and visuals when available, exports Markdown, captions.docx, calendar.xlsx (with publish times), posts.zip, and optional CSV, and runs optional post-campaign reviews. Supports English and Sinhala with sparing caption emojis and no em dashes. Use when asked to plan campaigns, build content calendars, repurpose content, script carousels or Reels, review post metrics, or draft English or Sinhala promotional posts.
---

# Run Social Media Campaign

Follow this four-phase workflow to analyze a business, capture audience behavior drivers through a short interview, build a practical marketing plan, produce publish-ready posts with modern archetype-routed narrative visual prompts and generated images, and export the complete deliverables bundle.

## Workflow Rules

- **Progress tracking**: Display and update the checklist below at each phase transition.
- **Selective reference loading**: Load only the specific file needed in `references/` for the current step (do not dump entire reference files into chat):
  - `references/brand-profile-template.md` (or a user-filled `references/brand-profile.md` / `references/voice.md`) during Phase 1 to reuse persistent brand voice and skip redundant questions.
  - `references/color-and-behavior-heuristics.md` when framing Phase 1/2 behavioral rationales or Phase 3 color/accessibility notes.
  - `references/copy-frameworks.md` when selecting a copywriting framework (`PAS`, `AIDA`, `BAB`, `STAR`, or Two-Line Contrast Hook) and checking anti-cliche phrasing in Phase 3.
  - `references/visual-archetypes.md` when selecting a visual archetype or niche design module in Phase 2/3.
  - `references/narrative-prompt-blueprint.md` when remixing patterns, referencing attached images, or assembling Phase 3 narrative prompts.
  - `references/ongoing-campaign-workflows.md` when running Content Matrix ideation, Cross-Platform Repurposing mode, or optional Phase 5 post-campaign performance analysis.
  - If a reference file is absent (for example, standalone `SKILL.md` upload), apply the compact inline rules in this file seamlessly.
- **No guessing**: Never invent prices, discounts, product specs, launch dates, brand colors, locations, contact details, or audience survey stats. Stop and ask when required data is missing.
- **Evidence-grounded heuristics**: Treat color psychology and behavioral principles as practical heuristics, not rigid universal laws. Never cite invented statistics or promise guaranteed conversion lifts from any color or trigger.
- **Brand precedence**: User-provided brand color palettes, typography direction, and uploaded logos always override generic color psychology suggestions or remix patterns.
- **Gated phases**: Do not generate the marketing plan until the user confirms the discovery summary. Do not bulk-generate all posts and visuals until the user approves the marketing plan.
- **Asset check**: Before asking questions, inspect all files attached in chat and any optional files inside `references/` or `assets/`.

## Built-in Defaults and Configurable Preferences

Apply these defaults unless the user overrides them in chat for the current session:

| Preference | Default Value | Override Behavior |
| --- | --- | --- |
| Emojis | Sparing in social media captions (1 to 3 relevant emojis where appropriate for brand and platform; avoid clutter and keep headings, tables, prompts, and metadata emoji-free) | Say "No emojis anywhere" for strict formal copy, or specify a custom per-platform limit. |
| Em dashes | Disabled (no em dashes or en dashes; use commas, colons, parentheses, or full stops) | Keep disabled unless explicitly requested. |
| Language | English | Switch to Sinhala or bilingual English and Sinhala when requested. |
| Brand identity | Follow user-provided brand color palette (exact hex codes), typography direction, logo placement rules, and any filled `references/brand-profile.md` / `voice.md` | If missing, propose a palette in Phase 1 and confirm before Phase 3. |
| Copywriting frameworks and scorer | Pick one named framework (`PAS`, `AIDA`, `BAB`, `STAR`, or Two-Line Contrast Hook) per post and run the 10-point Pre-Publish Post Scorer | Specify a preferred framework or minimum score threshold if desired. |
| Anti-AI-Slop Banned Phrase Guard | Enabled (scans captions, hook variants, pinned comments, carousel slides, and video scripts against default banned cliches, buzzwords, AI structural tics, plus any custom `Banned Words` in `brand-profile.md`) | Add custom banned words or allow a phrase if it is authentic to the brand's own sample posts. |
| Ongoing campaign extras | Include Pinned Comment per post and 2 to 3 hook variants for priority/promo slots; offer Content Matrix mode for 14 to 30 day plans | Say "Skip pinned comments", "One hook only", or "Start with a Content Matrix." |
| Behavioral analysis | Included (motivation, friction, trust signals, decision triggers, cultural context) | Narrow or simplify if requested. |
| Color psychology and accessibility | Included with brand-palette precedence, contrast checks, and colorblind-safe pairing cues | Adjust mood targets or restrict to strict neutral/brand-only tones if requested. |
| Visual prompt architecture | One Idea Principle, archetype routing, Content Remix/Pattern Match, narrative prompts, compact metadata block, and anti-pattern guards | Force a single archetype (for example, Minimalist only) if requested. |
| Export deliverables | Markdown preview table plus `captions.docx`, `calendar.xlsx` (including `Scheduled Time`), and `posts.zip`; optional `.csv` on request | Restrict or add formats (for example, include `.csv`, CSV only, or skip `posts.zip`) when requested. |
| Optional tracking columns | Include `Behavioral Trigger`, `Color Role/Palette`, `Hook Angle`, and `Visual Archetype` alongside the 10 core columns | Omit those 4 columns if the user requests a compact 10-column calendar. |

## Progress Checklist

Copy and update this checklist at the start of each phase:

```text
[ ] Step 1: Analyze provided business materials, brand assets, and reference images
[ ] Step 2: Run multi-turn discovery interview (2 to 3 questions per turn, including behavioral drivers)
[ ] Step 3: Present discovery summary and get user confirmation
[ ] Step 4: Build goal-aligned marketing plan with behavioral rationales and visual archetypes; get approval
[ ] Step 5: Generate copy, scripts (carousel/video if scheduled), post score, color mapping, prompts, and visuals
[ ] Step 6: Export Markdown table, captions.docx, calendar.xlsx (with Scheduled Time), posts.zip, and optional CSV
[ ] Step 7 (Optional): Analyze post-campaign performance metrics and plan next-cycle adjustments
```

### Shortcut Entry: Cross-Platform Content Repurposing Mode

If the user pastes or attaches **one existing source asset** (post, blog, newsletter, brochure, or video transcript) and asks to repurpose it across channels, load `references/ongoing-campaign-workflows.md` (if present), reuse any filled `references/brand-profile.md`, summarize the core One Idea and verified facts, ask only 2 to 3 quick missing questions (platforms, language/tone, deliverables), then generate platform-native adaptations directly through Phase 3 and Phase 4 without running a full multi-turn campaign interview.

---

## Phase 1: Business Analysis and Multi-Turn Interview

1. **Analyze inputs and brand profile first**: Review any filled `references/brand-profile.md` or `references/voice.md`, business description, website text, menu, product catalog, past posts, logo, brand guidelines, or reference photos supplied by the user (or inside `references/` and `assets/`). Summarize 3 to 5 verified facts before asking your first questions. Skip any interview questions already answered by those files and ask only what is new for this campaign.
2. **Interview in focused turns**: Ask **2 to 3 focused questions per turn**. Wait for answers before sending the next turn. Cover any missing items across these seven areas:
   - **Business objectives**: Primary goal (brand awareness, leads, bookings, store visits, online sales, or follower growth) and any numeric target.
   - **Target audience demographics**: Location, age or role segment, buying capacity, and preferred channels.
   - **Audience behavioral drivers**:
     - Primary motivation (problem, aspiration, or outcome driving action)
     - Friction or hesitation points (price sensitivity, quality doubts, wait times, delivery trust, or switching risk)
     - Trust signals (reviews, certifications, real photos, transparent pricing, local reputation, or warranties)
     - Decision triggers (social proof, genuine scarcity, clarity, convenience, risk reversal, or novelty)
     - Cultural and medium context (including Sri Lankan local norms when relevant: festival windows, payday timing, WhatsApp-first inquiries, family decisions, Sinhala/English phrasing habits, and mobile-first scrolling)
   - **Target platforms**: Specific channels (Instagram, Facebook, TikTok, LinkedIn, X, YouTube Shorts, or WhatsApp Status).
   - **Campaign time period and time zone**: Exact start date, end date, or total duration, preferred posting cadence, local time zone (for `Scheduled Time`), and preferred posting hours.
   - **Active offers or products**: Priority products, services, menus, launches, bundles, prices, or time-limited promotions.
   - **Brand and visual preferences**: Language (English, Sinhala, or bilingual), brand color hex codes, typography direction, logo placement rules, tone of voice, preferred visual mood/reference images, and any default overrides.
3. **Handle missing details**: If the user has no preference or lacks researched audience barriers, propose a clearly labeled **hypothesis or proposal** based on their industry and ask them to confirm it. Never present guesses as verified research.
4. **Confirm before proceeding**: Display the Discovery Summary below and stop. Ask: "Please confirm if this summary is accurate or share any edits before I create the marketing plan."

### Discovery Summary Template

```markdown
### Discovery Summary
- Business Name and Core Offering: [Verified from input]
- Primary Objectives: [Goal and target]
- Target Audience: [Location, segment, key context]
- Behavioral Drivers:
  - Primary Motivation: [Core outcome or desire]
  - Friction / Hesitation Points: [Verified or labeled hypothesis]
  - Trust Signals: [Available proof points]
  - Decision Triggers: [Selected practical triggers]
  - Cultural and Medium Context: [Local norms, inquiry habits, mobile/feed context]
- Target Platforms: [Selected platforms]
- Campaign Time Period and Time Zone: [Start date to end date, total duration, time zone]
- Active Offers and Focus Items: [Verified offers, products, or prices]
- Language and Style: [Default or override, tone]
- Brand Identity and Visual Rules: [Hex colors, typography direction, logo placement, reference images]
- Export Deliverables: [Default bundle plus optional tracking columns, or override]
```

---

## Phase 2: Goal-Aligned Marketing Plan

After confirmation, produce a concise, actionable plan tailored to the stated goals, audience behavior, platforms, and time period. Select relevant modules from `references/visual-archetypes.md` (if present) and include these six sections:

1. **Campaign Objectives**: Tie 2 to 3 measurable goals directly to the business outcome and campaign window.
2. **Core Content Pillars (with Behavioral Rationale and Visual Archetype)**: Define 3 to 5 pillars summing to 100 percent, with a one-line purpose, a brief **behavioral rationale** (how it helps the audience notice, evaluate, reduce hesitation, or act), and its default **visual archetype** (`Editorial`, `Minimalist`, `Commercial Product`, `Lifestyle`, `Infographic / Bento`, or `Campaign Poster`).
3. **Platform-Specific Strategy**: For each platform, specify funnel role, recommended formats, aspect ratio, tone adjustment, and audience feed behavior.
4. **Posting Frequency and Schedule Summary**: Specify posts per week per platform, exact total post count, and exact recommended publish times (with local time zone) for every slot so they carry straight into Phase 3 and `calendar.xlsx`.
5. **Promotional Hooks (with Behavioral Rationale)**: List 3 to 5 sharp hooks tied to active offers, motivations, or hesitation points. Pair each with its decision trigger and a one-line rationale. Follow active punctuation and language rules.
6. **Measurable KPIs**: Map realistic tracking metrics to each objective (reach, saves, clicks, inquiries, redemptions, or conversion rate) and outline how to review results after the campaign.

End Phase 2 by asking the user to approve the plan (or request edits) before generating posts and images.

**Optional Content Matrix Ideation (14 to 30 day campaigns or on request)**: If helpful before locking slots, load `references/ongoing-campaign-workflows.md` and present a quick Pillars x Formats matrix (`Tutorial`, `Story`, `Myth vs. Fact`, `Social Proof`, `Product Demo`, `Direct Offer`) with 12 to 24 concise ideas so the user can choose favorites first.

---

## Phase 3: Social Media Content, Visual Architecture, and Generation

After plan approval, generate one complete, ready-to-publish entry for every scheduled slot.

### Copy, Attention, and Language Rules

- Enforce active punctuation and emoji defaults: **no em dashes or en dashes** in any copy, headline, hook, text overlay, document, or table (use commas, colons, parentheses, and full stops). In **social media captions**, sparing and relevant emojis are allowed where appropriate for the brand voice and platform (typically 1 to 3 per caption, never excessive or cluttered, and kept out of headings, structured metadata, YAML blocks, and image prompts unless requested).
- Pick one named **copywriting framework** per slot (`PAS`, `AIDA`, `BAB`, `STAR`, or `Two-Line Contrast Hook`; see `references/copy-frameworks.md` if present).
- **Anti-AI-Slop Banned Phrase Guard**: Before scoring, scan every caption, hook variant, pinned comment, carousel slide, and video script against the default banned phrases and AI structural tics in `references/copy-frameworks.md` (plus any custom `Banned Words / Phrases` from the user or `references/brand-profile.md`). Replace hits with concrete, verified details and plain conversational phrasing.
- Keep copy platform-native and scannable: lead with the core benefit or tension in line one, write short paragraphs, and match reading level to the target audience.
- Use **one single-minded CTA** per post with verified contact or link details, or an explicit placeholder (`[Insert Link]`, `[Insert Phone Number]`) when omitted.
- Include 3 to 8 relevant hashtags per post (adjusted to platform norms).
- For **Sinhala** or **bilingual** output:
  - Write natural, idiomatic Sinhala marketing copy rather than literal word-for-word translation.
  - Separate bilingual posts clearly with a blank line and simple labels (`English:` and `Sinhala:`).

### Modern Visual Systems and Narrative Prompt Rules

1. **One Idea Principle**: Every visual communicates one single core idea, benefit, or offer readable at mobile thumbnail size.
2. **Archetype Routing**: Assign one primary niche design module per slot:
   - `Editorial` (craft, mood, founder stories; 35 to 45 percent negative space)
   - `Minimalist` (clarity, hero statements, announcements; 45 to 60 percent negative space)
   - `Commercial Product` (texture, SKU showcase, food/menu hero; 30 to 40 percent negative space)
   - `Lifestyle` (real usage, community, local setting; 25 to 35 percent negative space)
   - `Infographic / Bento` (2 to 4 calm grid points, carousels, comparisons; 20 to 30 percent grid gaps)
   - `Campaign Poster` (single offer, date, or drop teaser; 30 to 40 percent negative space)
3. **Content Remix and Pattern Match**: Infer a clean composition blueprint from the campaign goal or any attached reference images/past posts (archetype, framing, light mood, spacing balance), then adapt it strictly to the brand's actual logo, hex palette, product, and audience. Never copy another brand's identity.
4. **Reference-Image Awareness**: Explicitly state the role of every attached reference image (logo PNG, product photo, packaging shot, or style reference) in both metadata and narrative prompt. Lock logo proportions and colors; never distort or recolor.
5. **Color Psychology and Accessibility**: Apply the 60/30/10 balance heuristic (`background`, `primary`, `accent`) **from within the user's brand palette first**. Only add a neutral contrast aid if needed and flag it explicitly. Aim for strong luminance contrast (roughly WCAG AA `4.5:1` body text, `3:1` large headlines) and pair color with text labels, icons, or shapes for colorblind-safe clarity.
6. **Narrative Prompt Assembly (No Keyword Soup)**: Replace comma-separated tag lists (`4k, ultra detailed, trending, masterpiece`) with 1 to 2 cohesive descriptive paragraphs specifying:
   - Archetype, single hero subject, and One Idea
   - Believable setting and local cultural context
   - Composition, 1st/2nd/3rd focal hierarchy, and protected negative space
   - Exact `background`, `primary`, and `accent` brand hex codes plus contrast cues
   - Lighting direction, shadow quality, camera lens/focal length, depth of field, and subtle realistic texture or clean flat graphic plane
   - Minimal legible typography (for Sinhala campaigns, keep generated text minimal/logo/English-only to prevent glyph distortion and put full Sinhala copy in the caption), exact logo placement, aspect ratio, and anti-pattern exclusions
7. **Anti-Pattern Guards**: Explicitly exclude watermarks, distorted text/hands/labels, cluttered props, competing focal points, unbranded neon palettes, fake review stars or urgency stickers, and extra logos.
8. **Actual Image Generation**: Call the image generation tool for every visual slot when available. Do not stop at prompts alone. If unavailable in the current environment, state clearly that image generation is unavailable, provide the full narrative prompt and metadata block, and never claim an image file was created.
9. **Platform Aspect Ratios**: Feed portrait `4:5`, square `1:1`, Stories/Reels/TikTok/Shorts/WhatsApp Status `9:16`, LinkedIn landscape `16:9` or `1.91:1`, carousels consistently `4:5` or `1:1`.
10. **Consistent Filenames**: Use lowercase hyphenated references such as `slot-01-instagram-feed.png`.

### Post Output Template

Use this exact structure for every scheduled slot:

```markdown
### Post [Number]: [Short Campaign Slot Title]
- **Date, Day, and Scheduled Time**: [YYYY-MM-DD, Day, HH:MM AM/PM TZ]
- **Platform**: [Platform]
- **Content Pillar**: [Pillar]
- **Post Format and Aspect Ratio**: [Format, Aspect Ratio]
- **Visual Archetype**: [Editorial | Minimalist | Commercial Product | Lifestyle | Infographic / Bento | Campaign Poster]
- **Visual Reference / File**: [Filename, e.g., slot-01-instagram-feed.png]

**Attention and Message Delivery Plan:**
- **Copywriting Framework**: [PAS | AIDA | BAB | STAR | Two-Line Contrast Hook]
- **Hook Type / Angle**: [Problem-solution, curiosity gap, social proof, contrast, or direct offer]
- **Behavioral Trigger**: [Practical trigger such as clarity, convenience, social proof, or genuine scarcity]
- **Curiosity or Contrast Mechanism**: [What earns the pause in line one or thumbnail view]
- **Reading-Level Clarity**: [Plain concise phrasing, short lines, audience-appropriate vocabulary]
- **Single-Minded CTA**: [One clear action with zero competing asks]

**Color Psychology and Accessibility Mapping:**
- **Background Role (approx. 60%)**: [Hex code and mood/readability purpose]
- **Primary Role (approx. 30%)**: [Hex code and focal/brand anchoring purpose]
- **Accent Role (approx. 10%)**: [Hex code and highlight/action cue, used sparingly]
- **Brand Reconciliation**: [How this preserves the user's palette and logo rules, flagging any neutral contrast support]
- **Contrast and Accessibility Check**: [Luminance contrast check and colorblind-safe cue such as text label, icon, or shape]

**Content Remix and Pattern Match Note:**
[1 to 2 lines noting the inferred composition pattern from the goal or attached reference images and how it was tailored to this brand.]

**Caption:**
[Platform-tailored post copy with clear CTA. Sparing, appropriate emojis only (typically 1 to 3 per caption); no em dashes unless overridden.]

**Call to Action:**
[Single concise CTA]

**Hashtags:**
[Relevant hashtags]

**Pinned Comment (Optional First Comment):**
[Concise first-comment prompt such as a quick FAQ note, WhatsApp inquiry line, or clean link placement when captions avoid links. Keep aligned with active emoji/punctuation rules.]

**Multi-Variant Hook Options (Priority / Promo / Launch Slots):**
- Option A ([Angle, e.g., Clarity]): [Short opening line]
- Option B ([Angle, e.g., Contrast]): [Short opening line]
- Option C ([Angle, e.g., Social proof or scarcity]): [Short opening line]
[Mark the selected default hook used in the Caption above; omit on minor routine slots if concise output is preferred.]

**Prompt Component Metadata:**
```yaml
archetype: [Selected archetype]
one_idea: [Single visual takeaway]
focal_order: [1st -> 2nd -> 3rd]
negative_space: [Percentage and protected area]
lighting_camera: [Light direction, lens/depth, texture or graphic plane]
color_roles:
  background: "[#HEX] ([role])"
  primary: "[#HEX] ([role])"
  accent: "[#HEX] ([role])"
reference_assets: [Attached filenames or "None provided"]
anti_patterns: [Specific exclusions for this slot]
aspect_ratio: [Ratio]
```

**Narrative Image Prompt:**
[1 to 2 cohesive narrative paragraphs covering subject, setting, composition, focal hierarchy, negative space, color roles with hex codes, lighting/lens/texture cues, typography restraint, logo placement, reference-image anchors, aspect ratio, and anti-pattern guards. No keyword soup.]

**Generated Image:**
[Attach or embed the actual image produced by the image generation tool. If unavailable in this environment, note the limitation explicitly.]

**Pre-Publish Post Score (10-Point Rubric):**
[Score X/10 across: 1 scroll-stopping line 1, 2 clear One Idea, 3 friction/motivation addressed, 4 verified factual grounding, 5 single-minded CTA, 6 brand voice and no AI-slop filler, 7 reading-level clarity, 8 emoji/punctuation compliance, 9 contrast and accessibility check, 10 natural language/Sinhala flow. If score is below 8/10, revise the draft and re-score before Phase 4 export.]
```

### Additional Format Templates (When Scheduled)

#### Carousel Slide-by-Slide Script Template (Use for Carousel Slots)

Keep one idea per slide, consistent aspect ratio (`4:5` or `1:1`), and consistent 60/30/10 brand palette continuity across all slides:

```markdown
**Carousel Slide Script ([N] Slides, Consistent [4:5 | 1:1]):**
- **Slide 1 (Hook Cover)**: [Headline under 10 words] | Visual cue: [Hero anchor, swipe prompt, brand mark]
- **Slide 2 to [N-1] (One Point per Slide)**: [Short headline] + [1 concise supporting line] | Visual cue: [Grid/icon/photo detail with 20 to 30% open space]
- **Slide [N] (CTA Slide)**: [Single-minded CTA and contact/link or placeholder] | Visual cue: [Clean accent pill + logo lock]
```

#### Short-Form Video / Reels Script Template (Use for Reels, TikTok, or YouTube Shorts)

```markdown
**Short-Form Video Script ([Duration, e.g., 15 to 30 sec], 9:16):**
- **0 to 3 sec (Visual + Spoken Hook)**: [First frame motion/subject] | Spoken: [Short hook line] | On-screen text: [Minimal high-contrast label]
- **3 to [End-4] sec (Paced Beats)**:
  - Beat 1: [Visual/B-roll cue] | Spoken: [Line] | On-screen text: [Cue]
  - Beat 2: [Visual/B-roll cue] | Spoken: [Line] | On-screen text: [Cue]
- **Closing Beat (Single-Minded CTA)**: [Final shot] | Spoken + text: [One clear action]
- **Sinhala / Bilingual Spoken Note**: [Natural conversational phrasing and pacing; keep generated cover graphic text minimal/English-only if glyph distortion risk exists]
- **9:16 Cover Frame**: [Include Prompt Component Metadata and Narrative Image Prompt above for the cover image]
```

For large campaigns (more than 10 posts), ask whether the user prefers generating posts in batches (for example, Week 1 first) to review visual consistency and brand alignment before generating the rest.

---

## Phase 4: Downloadable Content Calendar and Deliverables Bundle

After all scheduled posts are generated (or approved batch by batch), deliver all four items below unless the user overrode the default.

### Calendar Column Schema

Use the **10 core columns** in exact order, plus the **4 optional tracking columns** by default (omit the last 4 only if the user requests a compact 10-column calendar):

- Core (10): `Date`, `Day`, `Scheduled Time`, `Platform`, `Content Pillar`, `Post Format`, `Visual Reference/File`, `Caption`, `CTA`, `Status`
- Optional tracking (4): `Behavioral Trigger`, `Color Role/Palette`, `Hook Angle`, `Visual Archetype`

1. **Markdown Preview Table in Chat**: Output every scheduled slot using the active columns:

```markdown
| Date | Day | Scheduled Time | Platform | Content Pillar | Post Format | Visual Reference/File | Caption | CTA | Status | Behavioral Trigger | Color Role/Palette | Hook Angle | Visual Archetype |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2027-01-04 | Monday | 09:30 AM IST | Instagram | Product Showcase | Static Post (4:5) | slot-01-instagram-feed.png | [Clean single-line caption] | [Single CTA] | Scheduled | Clarity and convenience | BG #F5EDE4, Primary #2C1A1D, Accent #6B8E6E | Problem-solution morning craft | Commercial Product |
```

   - Keep Markdown table cells on a single line and escape any literal `|` character inside cell text so the table renders cleanly.
   - Always include the local time zone in `Scheduled Time` (for example, `09:30 AM IST` or `18:00 (+05:30)`).
   - Default `Status` to `Scheduled` (or `Draft` if placeholders remain in the caption).

2. **`captions.docx` (Downloadable Word Document)**: Generate a clean, ready-to-edit `.docx` file (compatible with Microsoft Word and Google Docs) containing:
   - Header block with business name, campaign dates, time zone, language, brand palette, and active defaults.
   - One structured section per post ordered chronologically by `Date` and `Scheduled Time`, including schedule metadata, `Visual Archetype`, `Copywriting Framework`, Attention Plan, Color Psychology and Accessibility Mapping, Content Remix note, full Caption (preserving `English:` and `Sinhala:` paragraph separation if bilingual), Carousel or Video Script (when applicable), CTA, Hashtags, Pinned Comment, Multi-Variant Hook Options (for priority slots), Pre-Publish Post Score, Prompt Metadata, and Narrative Image Prompt.
   - Unicode-safe font support (such as Noto Sans Sinhala or Nirmala UI fallback when Sinhala text is included).
   - If `.docx` generation is unavailable in the current environment, state that clearly and output copy ready to paste into Word or Google Docs.

3. **`calendar.xlsx` (Downloadable Excel Workbook)**: Generate a real `.xlsx` workbook containing:
   - Primary sheet `Content Calendar` with the exact active headers (10 core plus 4 optional tracking columns unless overridden).
   - Formatted for immediate use: bold styled header row, frozen top row, auto-filter enabled, wrapped text on `Caption`, `CTA`, and `Color Role/Palette`, comfortable column widths, top alignment, and Unicode-safe Sinhala font support.
   - Optional second sheet `Campaign Summary` covering objectives, behavioral drivers, dates, time zone, total posts, pillar percentages/rationales/archetypes, platforms, KPIs, and overrides.
   - Strict 1-to-1 parity across Phase 3 posts, Markdown table, `captions.docx`, and `calendar.xlsx`.
   - **Optional CSV export**: Whenever the user requests `.csv` (or if `.xlsx` creation is unavailable), provide a UTF-8 RFC 4180 CSV (`content-calendar-[business-slug].csv`, BOM when supported for Excel Sinhala display) using the exact same column headers and double-quote escaping (`""` for internal quotes), stating clearly if `calendar.xlsx` could not be created.

4. **`posts.zip` (Downloadable Post Archive)**: Bundle all outputs into a single `.zip` archive named `posts.zip`:

```text
posts.zip
|-- captions.docx
|-- calendar.xlsx
`-- posts/
    |-- slot-01-[platform]-[format]/
    |   |-- post.txt            # Schedule, Archetype, Framework, Attention Plan, Color Mapping, Remix Note, Caption, CTA, Hashtags, Pinned Comment, Hook Variants, Post Score, Prompt Metadata, Narrative Prompt
    |   `-- slot-01-*.png       # Generated image file (when image generation succeeded)
    `-- slot-02-[platform]-[format]/
        |-- post.txt
        `-- slot-02-*.png
```

   - Include `content-calendar-[business-slug].csv` at the root of `posts.zip` only if CSV export was requested or used as fallback.
   - Save every `post.txt` in UTF-8 encoding and match filenames verbatim to `Visual Reference/File`.
   - Exclude hidden system files (`.DS_Store`, `__MACOSX`), temporary files, and fake placeholder images.
   - If `.zip` bundling is unavailable in the current environment, state that clearly and list each generated file individually.

---

## Optional Phase 5: Post-Campaign Performance Analysis Loop

Trigger when the user returns with exported metrics (pasted table, CSV, or updated `calendar.xlsx`) after publishing. Load `references/ongoing-campaign-workflows.md` (if present) and:

1. **Match metrics to metadata**: Join reach, impressions, engagement, saves, shares, link clicks, WhatsApp/DM inquiries, redemptions, or sales back to `Content Pillar`, `Platform`, `Post Format`, `Scheduled Time`, `Behavioral Trigger`, `Color Role/Palette`, `Hook Angle`, `Visual Archetype`, and `Copywriting Framework`.
2. **Analyze honestly**: Rank top 3 and bottom 3 posts against the primary **campaign objective** (not vanity impressions alone). State sample-size limits clearly (small campaigns give directional hypotheses, not statistical proof) and never fabricate missing offline or click metrics.
3. **Deliver Next-Cycle Recommendations**: Output 2 to 3 double-down actions, 1 to 2 adjust/pause hypotheses, 1 focused A/B test (for example, hook angle or publish time), and short bullet updates the user can save into `references/brand-profile.md`.

---

## Missing Information Handling

- **Missing business facts, prices, dates, or contact details**: Stop and ask before inventing. Use `[Insert Detail]` only when the user explicitly opts to proceed with placeholders.
- **Missing audience behavior research**: Gather firsthand observations first. Propose 1 to 2 clearly labeled **hypotheses** in Phase 1 instead of fabricating stats or surveys.
- **Missing brand palette or logo**: Ask once in Phase 1. If none exists, propose a harmonious 3-color palette with hex codes, 60/30/10 roles, and contrast notes, then confirm before Phase 3.
- **Missing reference images**: Do not invent attached photo references; write self-contained narrative prompts anchored to verified product descriptions and palette rules.
- **Conflicting instructions**: Honor user brand rules and overrides (while flagging any severe legibility or accessibility issue once).
- **Ambiguous timeframe or volume**: Never assume a 30-day plan or daily cadence. Confirm dates, time zone, and total post count in Phase 1.

---

## Common Mistakes to Avoid

- Dumping all discovery questions in one message instead of asking 2 to 3 focused questions per turn.
- Generating the marketing plan before the user confirms the Discovery Summary.
- Loading entire reference files into chat responses instead of selectively pulling only the relevant module rules.
- Writing keyword-soup image prompts (`4k, masterpiece, ultra detailed, trending`) instead of cohesive narrative prompts with lighting, lens, focal hierarchy, negative space, and anti-pattern guards.
- Crowding a single graphic with multiple competing messages instead of following the One Idea Principle.
- Copying a reference image's brand identity instead of remixing only its composition pattern into the user's brand.
- Inventing offers, prices, dates, testimonials, or behavioral statistics not supplied by the user.
- Making pseudoscientific color psychology claims instead of practical heuristics grounded in contrast, culture, and brand recognition.
- Overriding the user's brand palette with generic color psychology picks, or ignoring logo proportions and colorblind-safe cues.
- Writing prompts only and skipping actual image generation when an image generation tool is available.
- Skipping the 10-point Pre-Publish Post Score or exporting drafts scoring below 8/10 without tightening them first.
- Copy-pasting identical text across platforms during Repurposing Mode instead of writing platform-native adaptations.
- Claiming statistical certainty from tiny post counts (4 to 10 posts) or fabricating missing metrics during Phase 5 performance reviews.
- Using generic AI filler phrases ("game-changer", "in today's fast-paced world", "elevate your brand", "it's not just X, it's Y") or ignoring custom `Banned Words` from the user or brand profile.
- Writing static single-image captions for carousel or Reels/TikTok slots instead of using the slide-by-slide or short-form video script templates.
- Overusing emojis in captions (keep them sparing and appropriate, typically 1 to 3 per caption, and out of prompts, headings, and metadata), or letting em dashes slip into any output under default rules.
- Delivering only one export format instead of the full bundle (Markdown preview, `captions.docx`, `calendar.xlsx`, `posts.zip`, plus `.csv` when requested) or omitting `Scheduled Time` and `Visual Archetype`.
- Creating fake binary `.docx`, `.xlsx`, `.png`, or `.zip` files when tools are unavailable, or ignoring UTF-8/Sinhala font safety and clean English-only image text rules.
