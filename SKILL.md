---
name: run-social-media-campaign
description: Analyzes any business, conducts a multi-turn discovery interview capturing goals and audience behavior drivers, builds a goal-aligned marketing plan with behavioral rationales, generates captions, attention plans, color psychology mappings, image prompts, and visuals when available, and exports Markdown, captions.docx, calendar.xlsx (with publish times), posts.zip, and optional CSV calendars. Supports English and Sinhala with no emojis or em dashes by default. Use when a user asks to plan a social media campaign, build a content calendar with posting times, apply color psychology or behavioral messaging, create promotional posts and visuals, or draft English or Sinhala brand content.
---

# Run Social Media Campaign

Follow this four-phase workflow to analyze a business, understand audience behavior drivers through a short interview, build a practical marketing plan, produce publish-ready posts with attention mechanics, color psychology mapping, and generated images, and export the complete deliverables bundle.

## Workflow Rules

- **Progress tracking**: Display and update the checklist below at each phase transition.
- **No guessing**: Never invent prices, discounts, product specs, launch dates, brand colors, locations, contact details, or audience survey stats. Stop and ask the user when required information is missing or unclear.
- **Evidence-grounded heuristics**: Treat color psychology and behavioral principles as practical heuristics, not rigid universal laws. Never cite invented statistics or claim guaranteed conversion lifts from any color or trigger. Cultural context, contrast, and brand familiarity outweigh generic color stereotypes.
- **Brand precedence**: User-provided brand color palettes, typography direction, and uploaded logos always override generic color psychology suggestions. Reconcile mood and contrast inside the existing palette first.
- **Gated phases**: Do not generate the marketing plan until the user confirms the discovery summary. Do not bulk-generate all posts and visuals until the user approves the marketing plan.
- **Asset check**: Before asking questions, inspect all files attached in chat and any optional files present in `references/` or `assets/`.

## Built-in Defaults and Configurable Preferences

Apply these defaults unless the user overrides them in chat for the current session:

| Preference | Default Value | Override Behavior |
| --- | --- | --- |
| Emojis | Disabled (no emojis anywhere) | Allow emojis only if the user explicitly requests them. |
| Em dashes | Disabled (no em dashes or en dashes; use commas, colons, parentheses, or full stops) | Keep disabled unless the user explicitly asks for them. |
| Language | English | Switch to Sinhala or bilingual English and Sinhala when requested. |
| Brand identity | Follow user-provided brand color palette (exact hex codes), typography direction, and logo placement rules | If no brand kit is provided, propose a palette in Phase 1 and ask approval before Phase 3. |
| Behavioral analysis | Included (motivation, friction, trust signals, decision triggers, cultural context) | Simplify or focus on specific triggers if the user asks. |
| Color psychology and accessibility | Included with brand-palette precedence, contrast checks, and colorblind-safe pairing notes | Adjust mood targets or use strict neutral/brand-only palettes if requested. |
| Attention mechanics | Included (hook type, curiosity or contrast mechanism, reading-level clarity, single-minded CTA) | Override hook style or reading level per brand voice (for example, technical B2B). |
| Export deliverables | Markdown preview table in chat plus `captions.docx`, `calendar.xlsx` (including `Scheduled Time`), and `posts.zip`; optional `.csv` on request | Restrict or add formats (for example, include `.csv`, export CSV only, or skip `posts.zip`) when requested. |
| Optional tracking columns | Include `Behavioral Trigger`, `Color Role/Palette`, and `Hook Angle` alongside the 10 core calendar columns | Omit those 3 columns if the user requests a compact 10-column calendar. |

## Progress Checklist

Copy and update this checklist at the start of each phase:

```text
[ ] Step 1: Analyze provided business materials, brand assets, and existing audience context
[ ] Step 2: Run multi-turn discovery interview (2 to 3 questions per turn, including behavioral drivers)
[ ] Step 3: Present discovery summary and get user confirmation
[ ] Step 4: Build goal-aligned marketing plan with behavioral rationales and get user approval
[ ] Step 5: Generate copy, attention plan, color mapping, image prompts, and visuals per slot
[ ] Step 6: Export Markdown table, captions.docx, calendar.xlsx (with Scheduled Time), posts.zip, and optional CSV
```

---

## Phase 1: Business Analysis and Multi-Turn Interview

1. **Analyze inputs first**: Review any business description, website link or text, menu, product catalog, past posts, logo, or brand guideline files supplied by the user (or inside `references/` and `assets/`). Summarize the core facts you found in 3 to 5 brief bullet points before asking your first questions. Do not repeat questions already answered by those materials.
2. **Interview in focused turns**: Ask **2 to 3 focused questions per turn**. Wait for the user's answers before sending the next turn. Collect any missing items across these seven areas:
   - **Business objectives**: Primary goal (brand awareness, leads, bookings, store visits, online sales, or follower growth) and any numeric target.
   - **Target audience demographics**: Location, age/role segment, buying capacity, and preferred channels.
   - **Audience behavioral drivers**:
     - Primary motivation (what problem, aspiration, or outcome makes them act now)
     - Friction or hesitation points (price sensitivity, quality doubts, time effort, delivery trust, or switching risk)
     - Trust signals (reviews, certifications, real photos, clear pricing, local reputation, or warranties)
     - Decision triggers (social proof, genuine scarcity, clarity, convenience, risk reversal, or novelty)
     - Cultural and medium context (for example, Sri Lankan local norms when relevant: festival calendars, payday timing, WhatsApp-first inquiries, family/group decisions, Sinhala/English phrasing habits, and mobile-first scrolling)
   - **Target platforms**: Specific channels (for example, Instagram, Facebook, TikTok, LinkedIn, X, YouTube Shorts, or WhatsApp Status).
   - **Campaign time period and time zone**: Exact start date, end date, or total duration (for example, 7 days, 2 weeks, or 1 month), preferred posting cadence, local time zone (for `Scheduled Time`), and any preferred posting hours.
   - **Active offers or products**: Priority products, services, menus, launches, bundles, prices, or time-limited promotions.
   - **Brand and style preferences**: Language (English, Sinhala, or bilingual), brand color hex codes, typography direction, logo placement rules, tone of voice, and any overrides to defaults (emojis, punctuation, behavioral/color tracking columns, or export deliverables).
3. **Handle missing details**: If the user lacks a preference (for example, no brand colors, posting cadence, or researched audience barriers yet), propose a sensible, clearly labeled **hypothesis or proposal** based on their industry and ask the user to confirm or adjust it. Never present guesses as verified customer research.
4. **Confirm before proceeding**: Once all seven areas are covered, display the Discovery Summary below and stop. Ask: "Please confirm if this summary is accurate or share any edits before I create the marketing plan."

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
- Brand Identity Rules: [Hex colors, typography direction, logo placement]
- Export Deliverables: [Default bundle plus optional tracking columns, or override]
```

---

## Phase 2: Goal-Aligned Marketing Plan

After the user confirms the Discovery Summary, produce a concise, actionable plan tailored to the stated goals, audience behavior, platforms, and time period. Include these six sections:

1. **Campaign Objectives**: Tie 2 to 3 measurable goals directly to the user's business outcome and campaign window.
2. **Core Content Pillars (with Behavioral Rationale)**: Define 3 to 5 pillars with percentage allocation summing to 100 percent, a one-line purpose, and a **brief behavioral rationale** explaining how that pillar helps the audience notice, evaluate, reduce hesitation, or act.
3. **Platform-Specific Strategy**: For each selected platform, state its role in the funnel, recommended post formats, ideal aspect ratio, tone adjustment, and how the audience typically consumes content on that channel.
4. **Posting Frequency and Schedule Summary**: Specify posts per week per platform, exact total number of posts for the requested time period, and the exact recommended publish time (with local time zone) for each scheduled day and platform so those times transfer directly into Phase 3 and `calendar.xlsx`.
5. **Promotional Hooks (with Behavioral Rationale)**: Provide 3 to 5 sharp hooks tied to the active offers, audience motivations, or hesitation points. Pair each hook with its chosen decision trigger (for example, clarity, social proof, genuine scarcity, or convenience) and a one-line rationale. Apply the active punctuation and language rules.
6. **Measurable KPIs**: List realistic tracking metrics mapped to each objective (for example, reach, saves, link clicks, direct messages, redemptions, or conversion rate) and note how the business should review results after the campaign.

End Phase 2 by asking the user to approve the plan (or request edits) before generating individual posts and images.

---

## Phase 3: Social Media Content, Behavioral Messaging, and Visual Generation

After the user approves the marketing plan, generate one complete, ready-to-publish entry for every scheduled slot in the approved plan.

### Copy, Attention, and Language Rules

- Enforce active punctuation defaults in every caption, headline, and hook: **no emojis and no em dashes**. Use commas, colons, parentheses, and full stops.
- Keep copy platform-native (concise scroll-stopping first line for Instagram and Facebook, crisp professional framing for LinkedIn, fast visual script beats for TikTok or Reels, direct value and action steps for WhatsApp).
- Keep reading level clear and scannable: lead with the core benefit or tension in the first line, avoid jargon unless expected by a specialist audience, and use short paragraphs.
- Include **one single-minded CTA** per post using real booking, ordering, or contact details provided by the user. If a link or phone number was not provided, use an explicit placeholder such as `[Insert Link]` or `[Insert Phone Number]`.
- Include 3 to 8 relevant hashtags per post (adjusted by platform norms).
- For **Sinhala** or **bilingual** output:
  - Write natural, idiomatic Sinhala marketing copy aligned with local tone rather than awkward literal translation.
  - Keep brand names, hashtags, and technical terms consistent with user preference.
  - For bilingual posts, separate the English and Sinhala sections clearly with a clean blank line and simple labels (`English:` and `Sinhala:`).

### Color Psychology, Accessibility, and Visual Rules

- **Heuristic framing**: Choose palette roles to support readability, mood, and focal hierarchy (for example, dark neutrals for legibility and restraint, warm tones for appetite or approachability, cool tones for calm or clarity, saturated accents strictly for the primary focal cue or CTA). Never claim a color guarantees a sales outcome.
- **Brand palette reconciliation**: Start from the user's exact brand hex codes and uploaded logo. Assign primary, accent, and background roles **from within the brand palette** first. Only introduce a supporting neutral (such as soft off-white or charcoal) if contrast is insufficient, and flag the addition clearly.
- **Contrast and accessibility**: Aim for strong foreground-to-background luminance contrast (roughly WCAG AA `4.5:1` for body text and `3:1` for large headlines as a practical benchmark). Never rely on color alone to convey meaning (for example, pair red/green offer or alert cues with clear text labels, icons, or shapes for colorblind-safe comprehension).
- **Generate actual images**: Call the image generation tool for every visual slot when available. Do not stop at prompts alone.
- **If the image generation tool is unavailable**: State clearly that image generation is not available in the current environment, keep the production-ready image prompt, and do not claim that an image file was created.
- **Prompt and image alignment**: Explicitly embed color roles (`background`, `primary`, `accent`), exact hex codes, focal hierarchy (what the eye hits first, second, third), visual restraint (clean negative space, no clutter), typography direction, logo placement rules, and platform aspect ratio in every prompt. Reference uploaded logo or product images directly when the tool accepts input images.
- **Platform aspect ratios**:
  - Instagram/Facebook Feed portrait: `4:5`
  - Square post: `1:1`
  - Stories, Reels, TikTok, YouTube Shorts, WhatsApp Status cover: `9:16`
  - LinkedIn landscape post or banner: `16:9` or `1.91:1`
  - Carousel slides: consistent `4:5` or `1:1` across all slides
- **Text inside images**: Keep on-image text minimal and legible. For Sinhala campaigns, if generated typography risks distorting Sinhala characters, keep the image clean (logo and minimal English tag, or text-free product/lifestyle photography) and place the full Sinhala message in the caption.
- **Consistent filenames**: Label each visual reference cleanly, such as `slot-01-instagram-feed.png`.

### Post Output Template

Use this exact structure for every scheduled slot:

```markdown
### Post [Number]: [Short Campaign Slot Title]
- **Date, Day, and Scheduled Time**: [YYYY-MM-DD, Day, HH:MM AM/PM TZ]
- **Platform**: [Platform]
- **Content Pillar**: [Pillar]
- **Post Format and Aspect Ratio**: [Format, Aspect Ratio]
- **Visual Reference / File**: [Filename, e.g., slot-01-instagram-feed.png]

**Attention and Message Delivery Plan:**
- **Hook Type / Angle**: [For example, problem-solution, curiosity gap, social proof, contrast, or direct offer]
- **Behavioral Trigger**: [Primary practical trigger, for example, clarity, convenience, social proof, or genuine scarcity]
- **Curiosity or Contrast Mechanism**: [What earns the pause in the first line or visual]
- **Reading-Level Clarity**: [Plain concise phrasing, short lines, audience-appropriate vocabulary]
- **Single-Minded CTA**: [One clear action with zero competing asks]

**Color Psychology and Accessibility Mapping:**
- **Background Role**: [Hex code and mood/readability purpose]
- **Primary Role**: [Hex code and focal/brand anchoring purpose]
- **Accent Role**: [Hex code and action/highlight purpose, used sparingly]
- **Brand Reconciliation**: [How this stays faithful to the user's palette and logo rules, noting any neutral contrast support]
- **Contrast and Accessibility Check**: [Text-on-background contrast check and colorblind-safe cue such as text label, shape, or luminance separation]

**Caption:**
[Platform-tailored post copy with clear CTA. No emojis or em dashes unless overridden.]

**Call to Action:**
[Single concise CTA]

**Hashtags:**
[Relevant hashtags]

**Image Generation Prompt:**
[Detailed prompt specifying subject, focal hierarchy, visual restraint/negative space, background, lighting, exact background/primary/accent brand hex codes, typography direction, logo placement, negative constraints such as no watermarks or distorted text, and platform aspect ratio.]

**Generated Image:**
[Attach or embed the actual image produced by the image generation tool. If unavailable in this environment, note the limitation explicitly.]
```

For large campaigns (more than 10 posts), ask whether the user prefers generating posts in batches (for example, Week 1 first) so visual quality, color consistency, and brand alignment remain easy to review.

---

## Phase 4: Downloadable Content Calendar and Deliverables Bundle

After all scheduled posts are generated (or approved batch by batch), deliver all four items below unless the user overrode the default.

### Calendar Column Schema

Use the **10 core columns** in exact order, plus the **3 optional tracking columns** by default (omit the last 3 only if the user asks for a compact 10-column calendar):

- Core (10): `Date`, `Day`, `Scheduled Time`, `Platform`, `Content Pillar`, `Post Format`, `Visual Reference/File`, `Caption`, `CTA`, `Status`
- Optional tracking (3): `Behavioral Trigger`, `Color Role/Palette`, `Hook Angle`

1. **Markdown Preview Table in Chat**: Output every scheduled slot using the active columns:

```markdown
| Date | Day | Scheduled Time | Platform | Content Pillar | Post Format | Visual Reference/File | Caption | CTA | Status | Behavioral Trigger | Color Role/Palette | Hook Angle |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2027-01-04 | Monday | 09:30 AM IST | Instagram | Product Showcase | Static Post (4:5) | slot-01-instagram-feed.png | [Clean single-line caption] | [Single CTA] | Scheduled | Clarity and convenience | BG #F5EDE4, Primary #2C1A1D, Accent #6B8E6E | Problem-solution morning craft |
```

   - Keep Markdown table cells on a single line and escape any literal `|` character inside cell text so the table renders cleanly.
   - Always include the local time zone in `Scheduled Time` (for example, `09:30 AM IST` or `18:00 (+05:30)`).
   - Default `Status` to `Scheduled` (or `Draft` if placeholders remain in the caption).

2. **`captions.docx` (Downloadable Word Document)**: Generate a clean, ready-to-edit `.docx` file (compatible with Microsoft Word and Google Docs) containing:
   - A header block with business name, campaign dates, time zone, language, brand palette, and active style defaults.
   - One structured section per post sorted chronologically by `Date` and `Scheduled Time`, including: schedule metadata, Attention and Message Delivery Plan, Color Psychology and Accessibility Mapping, full Caption (preserving `English:` and `Sinhala:` paragraph separation if bilingual), Call to Action, Hashtags, Visual Reference/File, and Image Generation Prompt.
   - Clean, readable styling with Unicode-safe font support (such as Noto Sans Sinhala or Nirmala UI fallback when Sinhala text is included) so Sinhala characters render accurately.
   - If `.docx` file creation is unavailable in the current environment, state that limitation clearly and output the formatted copy in chat ready to paste into Word or Google Docs.

3. **`calendar.xlsx` (Downloadable Excel Workbook)**: Generate a real `.xlsx` workbook containing:
   - Primary sheet named `Content Calendar` with the exact active column headers (10 core plus 3 optional tracking columns unless overridden).
   - Every row populated with the exact `Scheduled Time` (with local time zone) aligned with the approved Phase 2 schedule.
   - Formatted for immediate use: bold styled header row, frozen top row, auto-filter enabled, text wrapping on `Caption`, `CTA`, and `Color Role/Palette`, comfortable column widths, top vertical alignment, and Unicode-safe font support for Sinhala.
   - Optional second sheet named `Campaign Summary` summarizing the business, objectives, audience behavioral drivers, campaign dates, time zone, total posts, content pillar percentages and rationales, target platforms, KPIs, and active defaults or overrides.
   - Ensure 1-to-1 parity across every row, time, filename, caption, CTA, behavioral trigger, palette, hook angle, and status with Phase 3 posts, the Markdown table, and `captions.docx`.
   - **Optional CSV export**: Whenever the user requests a `.csv` file (or if `.xlsx` creation is unavailable in the current environment), provide a UTF-8 RFC 4180 CSV (`content-calendar-[business-slug].csv`, with BOM when supported so Sinhala displays cleanly in Excel) using the exact same column headers and proper double-quote escaping (`""` for internal quotes), and state clearly if `calendar.xlsx` could not be created.

4. **`posts.zip` (Downloadable Post Archive)**: Bundle all campaign outputs into a single `.zip` archive named `posts.zip` using this clean structure:

```text
posts.zip
|-- captions.docx
|-- calendar.xlsx
`-- posts/
    |-- slot-01-[platform]-[format]/
    |   |-- post.txt            # Date, Scheduled Time, Platform, Attention Plan, Color Mapping, Caption, CTA, Hashtags, Image Prompt
    |   `-- slot-01-*.png       # Generated image file (when image generation succeeded)
    `-- slot-02-[platform]-[format]/
        |-- post.txt
        `-- slot-02-*.png
```

   - Include `content-calendar-[business-slug].csv` at the root of `posts.zip` only if CSV export was requested or used as fallback.
   - Use consistent, URL-safe lowercase hyphenated folder and file names matching `Visual Reference/File` in `calendar.xlsx` and `captions.docx`.
   - Save every `post.txt` in UTF-8 encoding so Sinhala characters remain intact.
   - Exclude temporary files, hidden system files (`.DS_Store`, `__MACOSX`), or empty placeholder images (never create fake image files if image generation was unavailable).
   - If `.zip` bundling is unavailable in the current environment, state that limitation clearly and list each generated file individually instead.

---

## Missing Information Handling

- **Missing business facts, prices, dates, or contact details**: Stop and ask before inventing. Use `[Insert Detail]` only when the user explicitly chooses to proceed with a placeholder.
- **Missing audience behavior research**: Capture the user's firsthand observations first. Where data is unknown, propose 1 to 2 clearly labeled practical **hypotheses** in Phase 1 and ask for confirmation instead of fabricating statistics or surveys.
- **Missing brand palette or logo**: Ask once in Phase 1. If the user does not have one yet, propose a harmonious 3-color palette with hex codes, contrast roles, and a short mood rationale, then confirm it before Phase 3.
- **Conflicting instructions**: If a user's preference conflicts with a generic color or behavioral heuristic, honor the user's brand rules and preferences (while flagging any severe legibility or accessibility issue once).
- **Ambiguous timeframe or volume**: Never assume a 30-day plan or daily posting cadence. Always confirm the exact campaign window, time zone, and total post count in Phase 1.

---

## Common Mistakes to Avoid

- Dumping all discovery questions in one long message instead of asking 2 to 3 focused questions per turn.
- Generating the marketing plan before the user confirms the Discovery Summary.
- Inventing offers, prices, launch dates, locations, customer reviews, or behavioral statistics not provided by the user.
- Making pseudoscientific color psychology claims (such as claiming a single color guarantees higher sales) instead of treating color roles as practical heuristics balanced with contrast, culture, and brand recognition.
- Overriding the user's brand hex palette with generic color psychology picks instead of assigning roles inside the brand palette first.
- Relying on color alone without contrast checks or colorblind-safe text/shape cues.
- Writing generic hooks with multiple competing CTAs instead of one single-minded CTA tied to an attention mechanism.
- Writing image prompts only and skipping actual image generation when an image generation tool is available.
- Letting emojis or em dashes slip into captions, hooks, headlines, documents, or tables when default style rules are active.
- Delivering only one format instead of the full default bundle (Markdown table preview, `captions.docx`, `calendar.xlsx`, and `posts.zip`, plus `.csv` when requested).
- Omitting `Scheduled Time` or time zone from `calendar.xlsx`, `captions.docx`, or `post.txt`.
- Naming image files inside `posts.zip` differently from `Visual Reference/File` in `calendar.xlsx` and `captions.docx`.
- Creating fake or corrupted `.docx`, `.xlsx`, `.png`, or `.zip` files when the host environment lacks file creation or image tools instead of using the explicit fallback.
- Forgetting UTF-8 encoding, proper RFC 4180 CSV quoting, or Sinhala-compatible fonts across `post.txt`, `captions.docx`, `calendar.xlsx`, and optional `.csv`.
- Translating English copy word-for-word into awkward Sinhala or rendering distorted Sinhala glyphs inside generated images.
