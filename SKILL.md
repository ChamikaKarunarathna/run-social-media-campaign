---
name: run-social-media-campaign
description: Analyzes any business, conducts a multi-turn discovery interview, builds a goal-aligned social media marketing plan, generates ready-to-publish captions, image prompts, and actual visual assets when an image generation tool is available, and exports a downloadable deliverables bundle containing captions.docx, calendar.xlsx with exact scheduled publish times, a Markdown preview table, and posts.zip with all posts and assets. Supports English and Sinhala copy, brand color palettes, and clean punctuation with no emojis and no em dashes by default. Use when a user asks to plan a social media campaign, build a marketing strategy or content calendar with posting times, create promotional posts and visuals for a business, launch a seasonal or product campaign, or draft English or Sinhala social media content following brand guidelines.
---

# Run Social Media Campaign

Follow this four-phase workflow to analyze a business, align on objectives through a short interview, build a practical marketing plan, produce publish-ready posts with generated images, and export a complete content calendar.

## Workflow Rules

- **Progress tracking**: Display and update the checklist below at each phase transition.
- **No guessing**: Never invent prices, discounts, product specs, launch dates, brand colors, locations, or contact details. Stop and ask the user when required information is missing or unclear.
- **Gated phases**: Do not generate the marketing plan until the user confirms the discovery summary. Do not bulk-generate all posts and visuals until the user approves the marketing plan.
- **Asset check**: Before asking questions, inspect all files attached in chat and any optional files present in `references/` or `assets/`.

## Built-in Defaults and Configurable Preferences

Apply these defaults unless the user overrides them in chat for the current session:

| Preference | Default Value | Override Behavior |
| --- | --- | --- |
| Emojis | Disabled (no emojis anywhere) | Allow emojis only if the user explicitly requests them. |
| Em dashes | Disabled (no em dashes or en dashes; use commas, colons, parentheses, or full stops) | Keep disabled unless the user explicitly asks for them. |
| Language | English | Switch to Sinhala or bilingual English and Sinhala when requested. |
| Brand identity | Follow user-provided brand color palette (exact hex codes), typography direction, and logo placement rules | If no brand kit is provided, ask once during Phase 1 before finalizing visuals. |
| Export deliverables | Markdown preview table in chat plus downloadable `captions.docx`, `calendar.xlsx` (including `Scheduled Time`), and `posts.zip` containing all posts and assets | Add or restrict formats (for example, CSV only or skip `posts.zip`) when explicitly requested. |

## Progress Checklist

Copy and update this checklist at the start of each phase:

```text
[ ] Step 1: Analyze provided business materials and brand assets
[ ] Step 2: Run multi-turn discovery interview (2 to 3 questions per turn)
[ ] Step 3: Present discovery summary and get user confirmation
[ ] Step 4: Build goal-aligned marketing plan and get user approval
[ ] Step 5: Generate post copy, image prompts, and actual images per slot
[ ] Step 6: Export Markdown calendar table, captions.docx, calendar.xlsx (with Scheduled Time), and posts.zip
```

---

## Phase 1: Business Analysis and Multi-Turn Interview

1. **Analyze inputs first**: Review any business description, website link or text, menu, product catalog, past posts, logo, or brand guideline files supplied by the user (or inside `references/` and `assets/`). Summarize the core facts you found in 3 to 5 brief bullet points before asking your first questions. Do not repeat questions already answered by those materials.
2. **Interview in focused turns**: Ask **2 to 3 focused questions per turn**. Wait for the user's answers before sending the next turn. Collect any missing items across these six areas:
   - **Business objectives**: Primary goal (brand awareness, leads, bookings, store visits, online sales, or follower growth) and any numeric target.
   - **Target audience**: Location, demographics, interests, and key pain points or buying triggers.
   - **Target platforms**: Specific channels (for example, Instagram, Facebook, TikTok, LinkedIn, X, YouTube Shorts, or WhatsApp Status).
   - **Campaign time period and time zone**: Exact start date, end date, or total duration (for example, 7 days, 2 weeks, or 1 month), preferred posting cadence, local time zone (for `Scheduled Time`), and any preferred posting hours if known.
   - **Active offers or products**: Priority products, services, menus, launches, bundles, prices, or time-limited promotions.
   - **User preferences**: Language (English, Sinhala, or bilingual), brand color hex codes, typography direction, logo placement rules, tone of voice, and any overrides to defaults (emojis, punctuation, or export format).
3. **Handle missing details**: If the user says they do not have a preference (for example, no brand colors or posting frequency yet), propose a sensible option based on their industry, label it clearly as a proposal, and ask them to approve it.
4. **Confirm before proceeding**: Once all six areas are covered, display the Discovery Summary below and stop. Ask: "Please confirm if this summary is accurate or share any edits before I create the marketing plan."

### Discovery Summary Template

```markdown
### Discovery Summary
- Business Name and Core Offering: [Verified from input]
- Primary Objectives: [Goal and target]
- Target Audience: [Location, segment, pain points]
- Target Platforms: [Selected platforms]
- Campaign Time Period and Time Zone: [Start date to end date, total duration, time zone]
- Active Offers and Focus Items: [Verified offers, products, or prices]
- Language and Style: [Default or override, tone]
- Brand Identity Rules: [Hex colors, typography direction, logo placement]
- Export Deliverables: [Markdown table, captions.docx, calendar.xlsx (with Scheduled Time), and posts.zip, or override]
```

---

## Phase 2: Goal-Aligned Marketing Plan

After the user confirms the Discovery Summary, produce a concise, actionable plan tailored to the stated goals, audience, platforms, and time period. Include these six sections:

1. **Campaign Objectives**: Tie 2 to 3 measurable goals directly to the user's business outcome and campaign window.
2. **Core Content Pillars**: Define 3 to 5 pillars with percentage allocation summing to 100 percent and a one-line purpose for each (for example, Product Showcase 35 percent, Social Proof 20 percent, Education 25 percent, Promotional Offers 20 percent).
3. **Platform-Specific Strategy**: For each selected platform, state its role in the funnel, recommended post formats, ideal aspect ratio, and tone adjustment.
4. **Posting Frequency and Schedule Summary**: Specify posts per week per platform, exact total number of posts for the requested time period, and the exact recommended publish time (with local time zone) for each scheduled day and platform so those times transfer directly into Phase 3 and `calendar.xlsx`.
5. **Promotional Hooks**: Provide 3 to 5 sharp hooks tied to the active offers, audience pain points, or seasonal timing. Apply the active punctuation and language rules.
6. **Measurable KPIs**: List realistic tracking metrics mapped to each objective (for example, reach, saves, link clicks, direct messages, redemptions, or conversion rate) and note how the business should review results at the end of the campaign.

End Phase 2 by asking the user to approve the plan (or request edits) before generating individual posts and images.

---

## Phase 3: Social Media Content and Visual Generation

After the user approves the marketing plan, generate one complete, ready-to-publish entry for every scheduled slot in the approved plan.

### Copy and Language Rules

- Enforce the active punctuation defaults in every caption, headline, and hook: **no emojis and no em dashes**. Use commas, colons, parentheses, and full stops.
- Keep copy platform-native (concise hooks for Instagram and Facebook, crisp professional framing for LinkedIn, fast visual script beats for TikTok or Reels, direct value and action steps for WhatsApp).
- Include one clear call to action (CTA) per post using real booking, ordering, or contact details provided by the user. If a link or phone number was not provided, use an explicit placeholder such as `[Insert Link]` or `[Insert Phone Number]`.
- Include 3 to 8 relevant hashtags per post (adjusted by platform norms).
- For **Sinhala** or **bilingual** output:
  - Write natural, idiomatic Sinhala marketing copy rather than word-for-word literal translation.
  - Keep brand names, hashtags, and technical terms consistent with user preference.
  - For bilingual posts, separate the English and Sinhala sections clearly with a clean blank line and simple labels (`English:` and `Sinhala:`).

### Visual and Image Generation Rules

- **Generate actual images**: Call the image generation tool for every visual slot. Do not stop at image prompts alone.
- **If the image generation tool is unavailable**: State clearly that image generation is not available in the current environment, keep the production-ready image prompt, and do not claim that an image file was created.
- **Brand alignment**: Explicitly embed the user's brand hex colors, lighting/mood, typography direction, and logo placement instructions (for example, top-right corner with clear padding, never distorted or recolored) into every image prompt. Reference uploaded logo or product images directly when the tool accepts input images.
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

**Caption:**
[Platform-tailored post copy with clear CTA. No emojis or em dashes unless overridden.]

**Call to Action:**
[Single concise CTA]

**Hashtags:**
[Relevant hashtags]

**Image Generation Prompt:**
[Detailed prompt specifying subject, composition, background, lighting, exact brand hex colors, typography direction, logo placement, negative constraints such as no watermarks or distorted text, and platform aspect ratio.]

**Generated Image:**
[Attach or embed the actual image produced by the image generation tool. If unavailable in this environment, note the limitation explicitly.]
```

For large campaigns (more than 10 posts), ask whether the user prefers generating all posts in batches (for example, Week 1 first) so visual quality and brand consistency remain easy to review.

---

## Phase 4: Downloadable Content Calendar and Deliverables Bundle

After all scheduled posts are generated (or approved batch by batch), deliver **all four** items below unless the user overrode the default:

1. **Markdown Preview Table in Chat**: Include every scheduled slot with these exact ten columns in order:

```markdown
| Date | Day | Scheduled Time | Platform | Content Pillar | Post Format | Visual Reference/File | Caption | CTA | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2027-01-04 | Monday | 09:30 AM IST | Instagram | Product Showcase | Static Post (4:5) | slot-01-instagram-feed.png | [Clean single-line caption] | [Single CTA] | Scheduled |
```

   - Keep Markdown table cells on a single line and escape any literal `|` character inside cell text so the table renders cleanly.
   - Always include the local time zone in `Scheduled Time` (for example, `09:30 AM IST` or `18:00 (+05:30)`).
   - Default the `Status` column to `Scheduled` (or `Draft` if placeholders remain in the caption).

2. **`captions.docx` (Downloadable Word Document)**: Generate a clean, ready-to-edit `.docx` file (compatible with Microsoft Word and Google Docs) containing:
   - A short header block with the business name, campaign dates, time zone, language, and active style rules.
   - One structured section per post ordered chronologically by `Date` and `Scheduled Time`, containing: Post number and title, Date, Day, Scheduled Time (with time zone), Platform, Content Pillar, Post Format and Aspect Ratio, Visual Reference/File, full Caption (preserving `English:` and `Sinhala:` paragraph separation if bilingual), Call to Action, Hashtags, and Image Generation Prompt.
   - Clean, readable styling with Unicode-safe font support (for example, Noto Sans Sinhala or Nirmala UI fallback when Sinhala text is included) so Sinhala characters render accurately.
   - If `.docx` file creation is unavailable in the current environment, state that limitation clearly and output the formatted copy in chat ready to paste into Word or Google Docs.

3. **`calendar.xlsx` (Downloadable Excel Workbook)**: Generate a real `.xlsx` workbook containing:
   - Primary sheet named `Content Calendar` with these exact ten column headers in order:

```text
Date, Day, Scheduled Time, Platform, Content Pillar, Post Format, Visual Reference/File, Caption, CTA, Status
```

   - Every row must include the exact `Scheduled Time` (with local time zone) aligned with the approved Phase 2 schedule.
   - Format for immediate use: bold styled header row, frozen header row, auto-filter enabled, text wrapping on `Caption` and `CTA`, comfortable column widths, top vertical alignment, and Unicode-safe font support for Sinhala.
   - Optional second sheet named `Campaign Summary` summarizing the business, objectives, campaign dates, time zone, total posts, content pillar percentages, target platforms, KPIs, and active defaults or overrides.
   - Ensure 1-to-1 parity across every row, time, filename, caption, CTA, and status with Phase 3 posts, the Markdown table, and `captions.docx`.
   - Optional CSV: If the user explicitly requests a `.csv` file (or if `.xlsx` generation is unavailable in the current environment), provide a UTF-8 RFC 4180 CSV with the exact same ten columns (including `Scheduled Time`) and state clearly if `calendar.xlsx` could not be created.

4. **`posts.zip` (Downloadable Post Archive)**: Bundle all campaign outputs into a single `.zip` archive named `posts.zip` using this clean folder structure:

```text
posts.zip
|-- captions.docx
|-- calendar.xlsx
`-- posts/
    |-- slot-01-[platform]-[format]/
    |   |-- post.txt            # Date, Scheduled Time, Platform, Pillar, Format, Caption, CTA, Hashtags, Image Prompt
    |   `-- slot-01-*.png       # Generated image file (when image generation succeeded)
    `-- slot-02-[platform]-[format]/
        |-- post.txt
        `-- slot-02-*.png
```

   - Use consistent, URL-safe lowercase hyphenated folder and file names matching `Visual Reference/File` in `calendar.xlsx` and `captions.docx`.
   - Save every `post.txt` in UTF-8 encoding so Sinhala characters remain intact.
   - Exclude temporary files, hidden system files (`.DS_Store`, `__MACOSX`), or empty placeholder images (never create fake image files if image generation was unavailable).
   - If `.zip` bundling is unavailable in the current environment, state that limitation clearly and list each generated file individually instead.

---

## Missing Information Handling

- **Missing business facts, prices, dates, or contact details**: Stop and ask before inventing. Use `[Insert Detail]` only when the user explicitly chooses to proceed with a placeholder.
- **Missing brand palette or logo**: Ask once in Phase 1. If the user does not have one yet, propose a harmonious 3-color palette with hex codes and confirm it before Phase 3.
- **Conflicting instructions**: If the user overrides a default (for example, asks for emojis in one campaign), honor the override for that session and confirm it in the Discovery Summary.
- **Ambiguous timeframe or volume**: Never assume a 30-day plan or daily posting cadence. Always confirm the exact campaign window and total post count in Phase 1.

---

## Common Mistakes to Avoid

- Dumping all discovery questions in one long message instead of asking 2 to 3 focused questions per turn.
- Generating the marketing plan before the user confirms the Discovery Summary.
- Inventing offers, prices, launch dates, locations, or customer testimonials not provided by the user.
- Writing image generation prompts only and skipping actual image generation when the image tool is available.
- Leaving brand hex colors, logo placement rules, or platform aspect ratios out of image prompts.
- Letting emojis or em dashes slip into captions, hooks, headlines, or tables when default style rules are active.
- Delivering only one format instead of the full default bundle (Markdown table preview, `captions.docx`, `calendar.xlsx`, and `posts.zip`).
- Omitting the `Scheduled Time` column or time zone from `calendar.xlsx`, `captions.docx`, or individual `post.txt` files.
- Naming image files inside `posts.zip` differently from the `Visual Reference/File` entries in `calendar.xlsx` and `captions.docx`.
- Creating fake or corrupted `.docx`, `.xlsx`, `.png`, or `.zip` files when the host environment lacks file creation or image tools instead of using the explicit fallback.
- Forgetting UTF-8 encoding or Sinhala-compatible fonts in `post.txt`, `captions.docx`, and `calendar.xlsx`.
- Translating English copy word-for-word into awkward Sinhala instead of writing natural local copy.
- Producing distorted Sinhala text inside generated images instead of keeping graphics clean and putting full Sinhala copy in the caption.
- Creating generic content pillars and vague KPIs that ignore the business goals stated in Phase 1.
- Generating an entire month of posts before confirming brand direction on the approved plan.
