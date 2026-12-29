# User Guide: `run-social-media-campaign`

This guide explains how to install, activate, customize, and get the best results from the `run-social-media-campaign` skill in Google Gemini Apps and Gemini CLI.

## 1. What This Skill Does

The `run-social-media-campaign` skill turns Gemini into a structured social media campaign strategist and content producer. It runs a guided four-phase workflow:

1. **Business Analysis and Multi-Turn Interview**: Reviews your uploaded business details and assets, then asks 2 to 3 focused questions per turn to fill any gaps before confirming a Discovery Summary.
2. **Goal-Aligned Marketing Plan**: Builds a practical strategy for your chosen time period with objectives, content pillars, platform strategy, posting frequency, promotional hooks, and measurable KPIs.
3. **Social Media Content and Visual Generation**: Creates platform-tailored captions, CTAs, hashtags, detailed image generation prompts, and actual generated images aligned with your brand palette and aspect ratios.
4. **Downloadable Content Calendar and Deliverables Bundle**: Outputs a 10-column Markdown preview table in chat (including exact `Scheduled Time`), a downloadable `captions.docx` Word document, a formatted `calendar.xlsx` Excel workbook, and a `posts.zip` archive containing all post assets and documents.

Built-in defaults keep copy clean (no emojis and no em dashes), default to English (with Sinhala and bilingual support available), follow your brand identity rules, and export the full deliverable bundle (`captions.docx`, `calendar.xlsx`, `posts.zip`, and Markdown preview). You can override any default directly in chat.

---

## 2. Installation and Upload Steps

### Option A: Upload to Gemini Apps (Web)

1. Open [gemini.google.com](https://gemini.google.com) and sign in to your Google account.
2. Open **Menu** (select **More** if needed).
3. Go to **Customize**, then select **Skills**.
4. Select **Create**, then choose **Upload**.
5. Upload one of the following:
   - The standalone `SKILL.md` file,
   - The full `run-social-media-campaign` folder, or
   - A `.zip` archive with `run-social-media-campaign/SKILL.md` (or `SKILL.md` directly) at the root level.
6. Verify that the skill name (`run-social-media-campaign`) and description appear cleanly in your Skills list and that the skill is enabled.

#### Upload Limits and Supported Files (Gemini Apps)

- **Maximum size**: 100 MB maximum for the `.zip` archive and total uncompressed contents.
- **Archive limits**: Maximum of 100 files per `.zip` archive and maximum nesting depth of 10 folder levels. Avoid duplicate file paths or parent directory references (`..`).
- **Supported supporting file types**: Text and document reference files such as `.md`, `.txt`, `.csv`, `.pdf`, and `.html`. Attach brand logos and reference photos (`.png`, `.jpg`, `.webp`) directly in chat when running a campaign, or check current upload rules in Gemini Apps.
- **Files to exclude**: Do not include executable code or scripts (such as `.js`, `.py`, `.ts`, or `.php`) in Gemini Apps skill uploads. Remove hidden system files (`.DS_Store`, `__MACOSX`, `.pyc`) before creating a `.zip` file.
- **Troubleshooting tip**: If a `.zip` upload fails validation, upload the uncompressed `run-social-media-campaign` folder directly instead.

### Option B: Install Locally for Gemini CLI

Gemini CLI discovers Agent Skills automatically from local skill directories using progressive disclosure (loading only the skill name and description at startup, then loading `SKILL.md` when activated after your confirmation).

Place the `run-social-media-campaign` folder in either location:

- **Workspace skill (project-specific, shareable in Git)**:
  `.gemini/skills/run-social-media-campaign/SKILL.md` (or `.agents/skills/run-social-media-campaign/SKILL.md`)
- **User skill (global across all projects)**:
  `~/.gemini/skills/run-social-media-campaign/SKILL.md` (or `~/.agents/skills/run-social-media-campaign/SKILL.md`)

You can also manage the skill with Gemini CLI commands:

```bash
# Install from a local path or Git repository globally
gemini skills install /path/to/run-social-media-campaign

# Install only for the current project workspace
gemini skills install /path/to/run-social-media-campaign --scope workspace

# Link a local folder while editing the skill
gemini skills link ./run-social-media-campaign
```

Inside an active Gemini CLI session, use these slash commands:

- `/skills list` to confirm `run-social-media-campaign` is discovered.
- `/skills reload` to pick up edits without restarting the session.
- `/skills enable run-social-media-campaign` or `/skills disable run-social-media-campaign` to toggle it on or off.

Note on visual generation: Creating actual image files inside Phase 3 requires an environment with an active image generation tool. If you run the skill in a text-only CLI session, Gemini will still deliver complete, production-ready image prompts and will clearly note that image files could not be generated in that environment.

---

## 3. Activation and Usage

### How to Activate the Skill

- **Explicit invocation with `/` or `@`**: In Gemini chat, type `/` to open the skills menu and select `run-social-media-campaign`, or type `@run-social-media-campaign` directly in your prompt.
- **Automatic triggering**: When the skill is enabled, Gemini reads its `description` metadata and can automatically activate it when you ask to plan a social media campaign, build a content calendar, create promotional posts and visuals for a business, or write English or Sinhala marketing content.

### How the 4-Phase Interactive Workflow Runs

1. **Share your business context and run Phase 1**: Attach any available files and describe your business. Gemini summarizes what it read and asks 2 to 3 focused questions per turn until it has your goals, audience, platforms, timeframe, active offers, and preferences. It pauses at the **Discovery Summary** until you confirm.
2. **Review and approve Phase 2**: After confirmation, Gemini generates your goal-aligned marketing plan (objectives, content pillars, platform strategy, posting cadence, hooks, and KPIs). Request edits if needed, then approve the plan to begin production.
3. **Generate posts and visuals in Phase 3**: Gemini produces one formatted entry per scheduled slot containing the caption, CTA, hashtags, detailed image generation prompt, and actual generated image aligned with your brand colors and aspect ratio. For campaigns larger than 10 posts, you can approve batch generation (for example, Week 1 first).
4. **Download your deliverables bundle in Phase 4**: Gemini presents a 10-column Markdown preview table in chat (including exact `Scheduled Time` and local time zone) and generates three downloadable files:
   - `captions.docx`: Clean Word document (also opens in Google Docs) containing every post's schedule, caption, CTA, hashtags, visual filename, and image prompt.
   - `calendar.xlsx`: Formatted Excel workbook with the full 10-column schedule (including `Scheduled Time`), wrapped text, frozen headers, auto-filters, and an optional `Campaign Summary` tab.
   - `posts.zip`: Organized archive bundling `captions.docx`, `calendar.xlsx`, and a `posts/` folder containing each slot's `post.txt` (UTF-8) and generated image file.

Note on file generation: Creating real `.docx`, `.xlsx`, `.zip`, and image files requires an environment with file execution and image generation tools. In text-only environments, Gemini notes the limitation honestly and supplies clean copy-pasteable content (including a UTF-8 CSV fallback for `calendar.xlsx`).

---

## 4. Configurable Preferences

All built-in rules can be customized per session simply by stating your preference in your opening prompt or during the Phase 1 interview.

| Preference | Default Value | How to Override in Chat |
| --- | --- | --- |
| Emoji usage | Disabled (no emojis) | Say: "Allow up to 2 relevant emojis per Instagram caption." |
| Punctuation style (em dashes) | Disabled (no em dashes or en dashes; commas and full stops only) | Say: "Em dashes are fine for this campaign." (Leave untouched to keep clean punctuation.) |
| Language selection | English | Say: "Write all captions in Sinhala" or "Provide bilingual English and Sinhala captions for every post." |
| Brand color palette | Follow user-provided hex codes and palette rules | Share hex codes directly, such as: "Use primary `#1B4332`, secondary `#D8F3DC`, and accent `#E9C46A`." |
| Typography and logo placement | Follow user-provided font direction and logo placement rules | Say: "Use clean modern sans-serif titles and place the uploaded logo in the top-right corner with generous padding." |
| Target social media platforms | Asked during Phase 1 (none assumed) | Name them upfront, such as: "Target Instagram, Facebook, and WhatsApp Status only." |
| Campaign time period and cadence | Asked during Phase 1 (none assumed) | Specify dates, such as: "Plan a 14-day campaign from January 5 to January 18 with 5 posts per week." |
| Export deliverables | Markdown preview table plus `captions.docx`, `calendar.xlsx` (with `Scheduled Time`), and `posts.zip` | Say: "Also include a CSV file", "Export only `calendar.xlsx`", or "Skip `posts.zip`." |
| Publishing time zone and hours | Confirmed during Phase 1 and assigned in Phase 2 (for `Scheduled Time`) | Specify directly, such as: "Schedule all posts in IST (+05:30) between 9:00 AM and 7:00 PM." |
| Tone of voice | Matched to brand and audience in Phase 1 | Specify your voice, such as: "Keep copy warm, concise, and neighborhood-friendly, never pushy." |
| Visual aspect ratios | Platform defaults (`4:5` feed, `1:1` square, `9:16` stories/reels, `16:9` landscape) | Specify preferences, such as: "Generate all static posts in `1:1` square format." |
| Sinhala text inside images | Clean visuals with minimal text; full Sinhala copy placed in captions | Say: "Keep all generated images text-free except our logo" or request short English overlay text. |
| Generation batching | All slots for 10 or fewer posts; optional weekly batching above 10 | Say: "Generate Week 1 posts and images first for review before continuing." |

---

## 5. Best Practices and Quick-Start Example

### Helpful Business Inputs Checklist

Before starting your campaign chat, attach or paste whichever items you already have:

- [ ] Short business overview (what you sell, location, hours, and unique selling points)
- [ ] Menu, product catalog, service list, or current pricing sheet
- [ ] Active offers, seasonal bundles, discount codes, or launch dates
- [ ] Official logo file (high-resolution PNG with transparent background preferred)
- [ ] Brand color palette (exact hex codes) and font or style preferences
- [ ] 2 to 3 past high-performing posts or sample captions that reflect your brand voice
- [ ] Website link, ordering link, booking link, or WhatsApp/phone contact details for CTAs
- [ ] Optional reference photos of your products, packaging, store, or team

### Ready-to-Use Starter Prompt

Copy, customize the bracketed sections, and paste into Gemini chat after activating the skill with `/` or `@`:

```text
@run-social-media-campaign

I want to plan and create a social media campaign for my business. I have attached our [menu/product catalog], [logo file], and [sample past posts].

Here is a quick overview:
- Business name and type: [for example, Ceylon Brew Cafe, specialty coffee and bakery in Colombo]
- Objective: [for example, increase weekend walk-in customers and takeaway pre-orders]
- Target platforms: [for example, Instagram and Facebook]
- Campaign period and time zone: [for example, 14 days from January 5 to January 18, Asia/Colombo IST (+05:30)]
- Brand colors: [for example, dark espresso #2C1A1D, warm cream #F5EDE4, and sage green #6B8E6E]
- Logo rule: [for example, place the attached logo in the top-right corner with clear margin]
- Preferences: [Keep default no emojis and no em dashes. Write bilingual English and Sinhala captions. Deliver the default bundle: Markdown table preview, captions.docx, calendar.xlsx with Scheduled Time, and posts.zip.]

Please analyze the attached materials first, then start the Phase 1 interview with 2 to 3 focused questions.
```

---

## 6. Quick Troubleshooting

- **Skill does not trigger automatically**: Invoke it directly with `/` or `@run-social-media-campaign`, and confirm it is toggled on under `Menu > Customize > Skills`.
- **Upload fails on `.zip`**: Make sure `SKILL.md` sits at the root of the archive (not nested several extra folders deep), total size is under 100 MB, there are no `.DS_Store` or `__MACOSX` hidden files, and try uploading the uncompressed folder instead.
- **Sinhala text looks garbled in spreadsheets or Word**: `calendar.xlsx`, `captions.docx`, and `post.txt` use UTF-8/Unicode formatting. Install or select a Sinhala-capable font (such as Noto Sans Sinhala or Nirmala UI) if squares appear in Excel or Word. If using a fallback `.csv` file in Excel, use **Data > Get Data > From File > From Text/CSV**, choose **65001: Unicode (UTF-8)**, and load the file (or import directly into Google Sheets).
- **Files could not be created as downloads**: Real `.docx`, `.xlsx`, `.zip`, and `.png` downloads require an environment with code/file execution and image generation enabled (such as Gemini Apps web with tools active). In text-only sessions, Gemini will tell you explicitly and supply clean Markdown/CSV fallbacks instead.
- **Missing or wrong image aspect ratio**: State the target format explicitly (for example, `4:5` Instagram feed or `9:16` Story cover) and re-run just that slot while keeping the rest of the calendar unchanged.
- **Too many questions at once**: Remind Gemini to stay in Phase 1 mode and ask only 2 to 3 focused questions per turn.
