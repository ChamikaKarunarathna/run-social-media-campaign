# User Guide: `run-social-media-campaign`

This guide explains how to install, update, activate, customize, and get the best results from the `run-social-media-campaign` skill in Google Gemini Apps and Gemini CLI.

## 1. What This Skill Does

The `run-social-media-campaign` skill guides Gemini through a four-phase social media campaign workflow grounded in practical human behavior heuristics and brand-safe color psychology:

1. **Business Analysis and Multi-Turn Interview**: Reviews your attached business details and brand assets, then asks 2 to 3 focused questions per turn covering goals, audience, behavioral drivers (motivation, friction, trust signals, decision triggers, and cultural/medium context including Sri Lankan local norms when relevant), platforms, timeframe, time zone, offers, and preferences. Pauses at a **Discovery Summary** until you confirm.
2. **Goal-Aligned Marketing Plan**: Creates a practical plan for your chosen period with objectives, content pillars (each with a brief behavioral rationale), platform strategy, exact scheduled publish times with time zone, promotional hooks (with trigger rationales), and measurable KPIs.
3. **Behavioral Messaging, Color Psychology, and Visual Generation**: Generates ready-to-publish posts containing an Attention and Message Delivery Plan, Color Psychology and Accessibility Mapping (with brand-palette precedence and colorblind-safe notes), platform-tailored captions, single-minded CTAs, hashtags, image prompts, and actual generated images when an image tool is available.
4. **Downloadable Content Calendar and Deliverables Bundle**: Outputs a Markdown preview table in chat (10 core columns plus 3 optional behavioral/color/hook tracking columns), `captions.docx`, `calendar.xlsx` (including exact `Scheduled Time`), `posts.zip` bundling all post folders and assets, and an optional UTF-8 `.csv` export when requested.

Built-in defaults keep copy clean (no emojis and no em dashes), default to English (with Sinhala and bilingual support available), preserve brand color palette precedence, treat color and behavioral principles as practical heuristics rather than rigid laws, and export the full deliverables bundle.

### Official Reference Specifications

This skill aligns with:
- Create and manage skills for Gemini Apps: `https://support.google.com/gemini/answer/17094296?hl=en&co=GENIE.Platform%3DAndroid`
- Write effective skills for Gemini Apps: `https://support.google.com/gemini/answer/17102773?hl=en`
- Creating Agent Skills (Gemini CLI): `https://geminicli.com/docs/cli/creating-skills/`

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
   - A `.zip` archive containing `run-social-media-campaign/SKILL.md` (wrapping the folder itself also keeps the archive compatible with other Agent Skills platforms such as Claude).
6. Verify that `run-social-media-campaign` and its description appear in your Skills list and that it is enabled.

#### Upload Limits and Supported Files (Gemini Apps)

- **Maximum size**: 100 MB maximum for the `.zip` archive and total uncompressed contents.
- **Archive limits**: Maximum of 100 files per `.zip` archive and maximum nesting depth of 10 folder levels. Avoid duplicate file paths or parent directory references (`..`).
- **Supported supporting file types**: Text and document reference files such as `.md`, `.txt`, `.csv`, `.pdf`, and `.html`. Attach brand logos and reference photos (`.png`, `.jpg`, `.webp`) directly in chat when running a campaign.
- **Files to exclude**: Do not include executable scripts (such as `.js`, `.py`, `.ts`, or `.php`) in Gemini Apps skill uploads. Strip hidden system files (`.DS_Store`, `__MACOSX`, `.pyc`) before creating a `.zip` file.
- **Troubleshooting tip**: If a `.zip` upload fails validation, upload the uncompressed `run-social-media-campaign` folder directly instead.

### Option B: Install Locally for Gemini CLI

Place the `run-social-media-campaign` folder in either location:

- **Workspace skill (project-specific, shareable in Git)**:
  `.gemini/skills/run-social-media-campaign/SKILL.md` (or `.agents/skills/run-social-media-campaign/SKILL.md`)
- **User skill (global across all projects)**:
  `~/.gemini/skills/run-social-media-campaign/SKILL.md` (or `~/.agents/skills/run-social-media-campaign/SKILL.md`)

Useful CLI commands:

```bash
# Install globally from a local folder or Git repository
gemini skills install /path/to/run-social-media-campaign

# Install only for the current project workspace
gemini skills install /path/to/run-social-media-campaign --scope workspace

# Link a local folder while editing
gemini skills link ./run-social-media-campaign
```

Inside an active Gemini CLI session:
- `/skills list` confirms `run-social-media-campaign` is discovered.
- `/skills reload` picks up edits without restarting the session.
- `/skills enable run-social-media-campaign` or `/skills disable run-social-media-campaign` toggles it on or off.

---

## 3. How to Apply This Update

If you already installed an earlier version of `run-social-media-campaign`, update it cleanly without creating duplicates:

1. **Gemini Apps (Web)**:
   - Open [gemini.google.com](https://gemini.google.com) and go to **Menu > Customize > Skills**.
   - Locate your existing `run-social-media-campaign` entry.
   - Replace its instructions by editing/uploading the updated `SKILL.md`, or remove the old entry and select **Create > Upload** to upload the updated `SKILL.md`, folder, or clean `.zip` archive (under 100 MB, no hidden system files).
   - Confirm only one enabled copy named `run-social-media-campaign` appears, then start a fresh chat so the new behavioral, color psychology, and deliverables rules load cleanly.
2. **Gemini CLI (Local)**:
   - Overwrite `SKILL.md` (and `README.md` if stored alongside it) inside `.gemini/skills/run-social-media-campaign/` or `~/.gemini/skills/run-social-media-campaign/` (if installed via `gemini skills link`, editing your source folder updates it automatically).
   - Run `/skills reload` inside your active Gemini CLI session, then `/skills list` to confirm the updated description is loaded.

---

## 4. Activation and Usage

### How to Activate the Skill

- **Explicit invocation with `/` or `@`**: In Gemini chat, type `/` to open the skills menu and pick `run-social-media-campaign`, or type `@run-social-media-campaign` in your prompt.
- **Automatic triggering**: When enabled, Gemini reads the `description` metadata and can automatically activate the skill on matching requests (campaign planning, content calendars with posting times, behavioral messaging, color psychology guidance, or English/Sinhala promotional posts).

### How the 4-Phase Interactive Workflow Runs

1. **Phase 1 (Discovery and Behavioral Drivers)**: Share your business context and attach assets. Gemini summarizes verified facts first, asks 2 to 3 focused questions per turn (including audience motivations, friction points, trust signals, decision triggers, and local cultural context), clearly labels any proposed hypotheses if data is missing, and waits at the **Discovery Summary** until you confirm.
2. **Phase 2 (Goal-Aligned Plan with Rationales)**: After confirmation, Gemini creates your marketing plan with objectives, content pillars (each with a behavioral rationale), platform strategy, exact posting times with local time zone, hooks (with trigger rationales), and measurable KPIs. It waits for your approval before generating posts.
3. **Phase 3 (Attention, Color Psychology, Copy, and Visuals)**: For each approved slot, Gemini generates an Attention and Message Delivery Plan, Color Psychology and Accessibility Mapping (keeping your brand palette primary), caption, single-minded CTA, hashtags, detailed image prompt, and actual generated image (when an image tool is available). For campaigns over 10 posts, Gemini asks whether to work in weekly batches.
4. **Phase 4 (Calendar and Deliverables Bundle)**: Gemini delivers:
   - A **Markdown preview table** in chat (10 core columns plus 3 optional tracking columns: `Behavioral Trigger`, `Color Role/Palette`, `Hook Angle`).
   - **`captions.docx`**: Editable Word document (also opens in Google Docs) sorted chronologically with schedule metadata, attention plan, color mapping, full captions, CTAs, hashtags, and prompts.
   - **`calendar.xlsx`**: Formatted Excel workbook with exact `Scheduled Time`, wrapped cells, frozen header row, auto-filter, optional `Campaign Summary` tab, and Unicode-safe Sinhala font support.
   - **`posts.zip`**: Organized archive with `captions.docx`, `calendar.xlsx`, and `posts/slot-XX-[platform]-[format]/` folders containing UTF-8 `post.txt` files and generated images.
   - **Optional `.csv` file**: Produced on request (or as fallback if `.xlsx` creation is unavailable) in UTF-8 RFC 4180 format.

Note on file and image tools: Creating real `.docx`, `.xlsx`, `.zip`, and `.png` files requires an environment with file/code execution and image generation enabled. In text-only environments, Gemini notes the limitation explicitly and supplies clean copy-pasteable fallbacks without claiming files were created.

---

## 5. Configurable Preferences

State any override in your opening prompt or during Phase 1. Built-in defaults reset cleanly in each new chat.

| Preference | Default Value | How to Override in Chat |
| --- | --- | --- |
| Emoji usage | Disabled (no emojis) | Say: "Allow up to 2 relevant emojis per Instagram caption." |
| Punctuation style (em dashes) | Disabled (no em dashes or en dashes; commas and full stops only) | Say: "Em dashes are fine for this campaign." |
| Language selection | English | Say: "Write all captions in Sinhala" or "Provide bilingual English and Sinhala captions for every post." |
| Brand color palette and precedence | User-provided hex palette and logo take precedence over generic color psychology cues | Share hex codes directly, such as: "Use background `#F5EDE4`, primary `#2C1A1D`, and accent `#6B8E6E` strictly." |
| Color psychology and accessibility | Enabled as practical heuristics with contrast checks (target AA `4.5:1` / `3:1`) and colorblind-safe pairing cues | Say: "Keep visuals monochrome using `#111111` and `#FFFFFF` only" or "Prioritize calm, muted editorial tones." |
| Behavioral analysis depth | Enabled (motivation, friction, trust signals, decision triggers, cultural context including Sri Lankan norms when relevant) | Say: "Focus mainly on social proof and convenience triggers for busy working parents." |
| Attention mechanics and reading level | Short scannable lines, clear hook mechanism, one single-minded CTA | Say: "Use a technical B2B reading level suitable for software architects." |
| Target social media platforms | Asked during Phase 1 (none assumed) | Name them upfront, such as: "Target Instagram, Facebook, and WhatsApp Status only." |
| Campaign time period, cadence, and time zone | Asked during Phase 1; exact `Scheduled Time` assigned in Phase 2 | Say: "14 days from January 5 to January 18, Asia/Colombo IST (+05:30), 5 posts per week." |
| Calendar tracking columns | 10 core columns plus 3 optional columns (`Behavioral Trigger`, `Color Role/Palette`, `Hook Angle`) | Say: "Give me a compact 10-column calendar without the behavioral, color, or hook columns." |
| Export deliverables | Markdown table plus `captions.docx`, `calendar.xlsx`, and `posts.zip` (optional `.csv` on request) | Say: "Also include a CSV file", "Export CSV only", or "Skip `posts.zip`." |
| Visual aspect ratios | Platform defaults (`4:5` feed, `1:1` square, `9:16` stories/reels, `16:9` landscape) | Say: "Generate all static posts in `1:1` square format." |
| Sinhala text inside images | Clean visuals with minimal text; full Sinhala copy placed in captions | Say: "Keep all generated images text-free except our logo." |
| Generation batching | All slots for 10 or fewer posts; optional weekly batching above 10 | Say: "Generate Week 1 posts and images first for review." |

---

## 6. Best Practices and Quick-Start Example

### Helpful Business Inputs Checklist

Before starting a campaign chat, attach or paste whichever items you already have:

- [ ] Short business overview (what you sell, location, hours, and unique selling points)
- [ ] Menu, product catalog, service list, or current pricing sheet
- [ ] Active offers, seasonal bundles, discount codes, or launch dates
- [ ] Official logo file (high-resolution PNG with transparent background preferred)
- [ ] Brand color palette (exact hex codes) and font or style preferences
- [ ] Any firsthand notes on customer hesitations, common questions, or top trust signals (reviews, warranties, awards)
- [ ] 2 to 3 past high-performing posts or sample captions reflecting your brand voice
- [ ] Website link, ordering link, booking link, or WhatsApp/phone contact details for CTAs
- [ ] Optional reference photos of products, packaging, store, or team

### Ready-to-Use Starter Prompt

Copy, customize the bracketed sections, and paste into Gemini chat after activating the skill with `/` or `@`:

```text
@run-social-media-campaign

I want to plan and create a social media campaign for my business. I have attached our [menu/product catalog], [logo file], and [sample past posts].

Here is a quick overview:
- Business name and type: [for example, Ceylon Brew Cafe, specialty coffee and bakery in Colombo]
- Objective: [for example, increase weekend walk-in customers and takeaway pre-orders]
- Audience notes: [for example, Colombo young professionals and families; common hesitation is parking and weekend wait times; trust signals are fresh daily bakes and Google reviews]
- Target platforms: [for example, Instagram and Facebook]
- Campaign period and time zone: [for example, 14 days from January 5 to January 18, Asia/Colombo IST (+05:30)]
- Brand colors: [for example, background #F5EDE4, primary #2C1A1D, accent #6B8E6E]
- Logo rule: [for example, place the attached logo in the top-right corner with clear padding]
- Preferences: [Keep default no emojis and no em dashes. Write bilingual English and Sinhala captions. Include the behavioral, color, and hook columns. Deliver the full bundle: Markdown table, captions.docx, calendar.xlsx with Scheduled Time, and posts.zip (plus CSV).]

Please analyze the attached materials first, then start the Phase 1 interview with 2 to 3 focused questions.
```

---

## 7. Quick Troubleshooting

- **Skill does not trigger automatically**: Invoke it directly with `/` or `@run-social-media-campaign`, and verify it is enabled under **Menu > Customize > Skills** (or `/skills list` in Gemini CLI).
- **Updated instructions are not taking effect**: Remove duplicate copies under Skills, start a fresh chat in Gemini Apps, or run `/skills reload` in Gemini CLI.
- **Color psychology clashes with brand identity**: Confirm your exact brand hex codes in Phase 1; brand identity always takes precedence, and Gemini will only suggest a supporting neutral when text contrast needs help.
- **Upload fails on `.zip`**: Confirm `SKILL.md` is included cleanly (not hidden in deep nested folders), total size is under 100 MB, there are no `.DS_Store` or `__MACOSX` files, and try uploading the uncompressed folder if needed.
- **Sinhala text looks garbled in Word, Excel, or CSV**: Select a Sinhala-capable font (such as Noto Sans Sinhala or Nirmala UI) in Word or Excel. For optional `.csv` files in Excel, use **Data > Get Data > From File > From Text/CSV**, choose **65001: Unicode (UTF-8)**, and load (or import directly into Google Sheets).
- **Files or images could not be generated as downloads**: Real `.docx`, `.xlsx`, `.zip`, and `.png` outputs require active file/code execution and image generation tools. In text-only sessions, Gemini explains the limitation and provides copy-pasteable copy, prompts, and UTF-8 CSV data instead.
