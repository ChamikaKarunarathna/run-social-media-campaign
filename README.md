# User Guide: `run-social-media-campaign`

Live Guide and Overview: https://run-social-media-campaign-skill.vercel.app/

This guide explains how to install, update, activate, customize, and get the best results from the `run-social-media-campaign` skill across **Google Gemini** (Gemini Apps and Gemini CLI), **Anthropic Claude** (Claude.ai, Claude Desktop, and Claude Code), and other **Agent Skills** compatible tools.

## 1. What This Skill Does

The `run-social-media-campaign` skill runs a four-phase social media campaign workflow combining practical behavioral heuristics, brand-safe color psychology, and modern visual prompt architecture:

1. **Business Analysis and Multi-Turn Interview**: Reads any filled persistent brand profile (`references/brand-profile.md` or `voice.md`), reviews attached business files and reference images, then asks 2 to 3 focused questions per turn covering objectives, audience, behavioral drivers (motivation, friction, trust signals, decision triggers, and cultural/medium context including Sri Lankan local norms when relevant), platforms, timeframe, time zone, offers, and brand preferences. Pauses at a **Discovery Summary** until you confirm.
2. **Goal-Aligned Marketing Plan**: Creates a practical plan with objectives, content pillars (with behavioral rationales and default visual archetypes), platform strategy, exact scheduled publish times with local time zone, hooks (with trigger rationales), and measurable KPIs.
3. **Behavioral Messaging, Frameworks, Visual Architecture, and Post Scoring**: Selects a named copywriting framework (`PAS`, `AIDA`, `BAB`, `STAR`, or Two-Line Contrast Hook) with anti-cliche phrasing guards, generates optional Pinned Comments and multi-variant hooks for priority posts, routes every slot to a visual archetype using the One Idea Principle, applies Content Remix and 60/30/10 color psychology with accessibility checks, writes narrative image prompts with YAML metadata, uses dedicated slide-by-slide Carousel and Short-Form Video/Reels script templates when scheduled, generates actual images (when available), and scores every draft with a 10-point **Pre-Publish Post Scorer** (revising anything below 8/10).
4. **Downloadable Content Calendar and Deliverables Bundle**: Outputs a Markdown preview table in chat (10 core columns plus 4 optional tracking columns: `Behavioral Trigger`, `Color Role/Palette`, `Hook Angle`, and `Visual Archetype`), `captions.docx`, `calendar.xlsx` (including exact `Scheduled Time`), `posts.zip` bundling all post folders and assets, and an optional UTF-8 `.csv` export when requested.
5. **Ongoing Campaign Modes (Optional)**: Supports **Content Matrix** ideation (`Pillars x Formats` for 14 to 30 day plans), a **Cross-Platform Content Repurposing** shortcut (turn one blog, post, brochure, or transcript into platform-native posts), and **Phase 5 Post-Campaign Performance Analysis** (review exported metrics back against pillars, triggers, hooks, archetypes, and publish times to guide your next cycle).

Modular preset files inside `references/` keep context lean so the agent (Gemini, Claude, or another compatible runtime) loads only the design module, prompt blueprint, copy framework, brand profile, or heuristic table needed for the current task. Built-in defaults keep copy clean (sparing, appropriate emojis in social media captions only and no em dashes), default to English (with Sinhala and bilingual support available), and keep your brand color palette and logo rules primary.

### Official Reference Specifications

This skill follows the open **Agent Skills** standard (`https://agentskills.io/`) and aligns with:
- Create and manage skills for Gemini Apps: `https://support.google.com/gemini/answer/17094296?hl=en&co=GENIE.Platform%3DAndroid`
- Write effective skills for Gemini Apps: `https://support.google.com/gemini/answer/17102773?hl=en`
- Creating Agent Skills (Gemini CLI): `https://geminicli.com/docs/cli/creating-skills/`
- The Complete Guide to Building Skills for Claude: `https://resources.anthropic.com/hubfs/The-Complete-Guide-to-Building-Skill-for-Claude.pdf`

---

## 2. Visual Archetypes and Narrative Prompt Workflow

### Six Niche Visual Archetypes

Each post slot is routed by campaign goal using the **One Idea Principle** (one clear takeaway per frame):

| Archetype | Best Use Case | Target Negative Space | Core Visual Focus |
| --- | --- | --- | --- |
| **Editorial** | Brand story, craft, founder voice, artisan hospitality | 35 to 45 percent | Natural directional light, tactile texture, calm mood |
| **Minimalist** | Hero announcements, crisp statements, skincare, SaaS clarity | 45 to 60 percent | Single anchor subject, diffused light, quiet restraint |
| **Commercial Product** | Menu items, SKU launches, packaging, e-commerce | 30 to 40 percent | Sharp hero product (40 to 55 percent of frame), controlled key/rim light |
| **Lifestyle** | Real-world usage, community trust, daily routines | 25 to 35 percent | Authentic candid moment in believable local context |
| **Infographic / Bento** | Carousels, how-to steps, comparisons, objection handling | 20 to 30 percent grid gaps | 2 to 4 flat grid tiles, crisp margins, readable hierarchy |
| **Campaign Poster** | Seasonal offers, drops, weekend promos, events | 30 to 40 percent | Single offer hook readable in under two seconds |

### How Narrative Prompting Works

Instead of long comma-separated keyword lists, every Phase 3 slot produces:
1. **Content Remix and Pattern Match Note**: Adapts the composition pattern from your goal or attached reference images directly to your brand identity (without copying another brand).
2. **Prompt Component Metadata**: A compact YAML summary capturing `archetype`, `one_idea`, `focal_order`, `negative_space`, `lighting_camera`, `color_roles`, `reference_assets`, `anti_patterns`, and `aspect_ratio`.
3. **Narrative Image Prompt**: 1 to 2 cohesive paragraphs integrating subject, local setting, 1st/2nd/3rd focal hierarchy, 60/30/10 brand hex roles, lighting/lens/texture cues, minimal typography (keeping Sinhala text out of generated pixels to avoid distortion), exact logo placement, and anti-pattern exclusions.
4. **Actual Generated Image**: Produced via the active image generation tool whenever available (for example, built-in image generation in Gemini Apps or a connected image MCP tool in Claude; otherwise the agent states the limitation clearly and provides the complete prompt).

---

## 3. Installation and Upload Steps

### Option A: Upload to Gemini Apps (Web)

1. Open [gemini.google.com](https://gemini.google.com) and sign in to your Google account.
2. Open **Menu** (select **More** if needed).
3. Go to **Customize**, then select **Skills**.
4. Select **Create**, then choose **Upload**.
5. Upload the full `run-social-media-campaign` folder (recommended so the modular `references/` files are included), a `.zip` archive containing `run-social-media-campaign/SKILL.md` and `references/`, or the standalone `SKILL.md` file (the skill falls back cleanly to inline rules if uploaded standalone).
6. Verify that `run-social-media-campaign` and its description appear in your Skills list and that it is enabled.

#### Upload Limits and Supported Files (Gemini Apps)

- **Maximum size**: 100 MB maximum for the `.zip` archive and total uncompressed contents.
- **Archive limits**: Maximum of 100 files per `.zip` archive and maximum nesting depth of 10 folder levels. Avoid duplicate file paths or parent directory references (`..`).
- **Supported supporting file types**: Text and document reference files such as `.md`, `.txt`, `.csv`, `.pdf`, and `.html`. Attach brand logos and reference photos (`.png`, `.jpg`, `.webp`) directly in chat during a campaign.
- **Files to exclude**: Do not include executable scripts (such as `.js`, `.py`, `.ts`, or `.php`) in Gemini Apps skill uploads. Remove hidden system files (`.DS_Store`, `__MACOSX`, `.pyc`) before creating a `.zip` archive.
- **Troubleshooting tip**: If a `.zip` upload fails validation, upload the uncompressed `run-social-media-campaign` folder directly instead.

### Option B: Install Locally for Gemini CLI

Place the `run-social-media-campaign` folder (including `SKILL.md` and `references/`) in either location:

- **Workspace skill (project-specific, shareable in Git)**:
  `.gemini/skills/run-social-media-campaign/` (or `.agents/skills/run-social-media-campaign/`)
- **User skill (global across all projects)**:
  `~/.gemini/skills/run-social-media-campaign/` (or `~/.agents/skills/run-social-media-campaign/`)

Useful CLI commands:

```bash
# Install globally from a local folder or repository
gemini skills install /path/to/run-social-media-campaign

# Install only for the current project workspace
gemini skills install /path/to/run-social-media-campaign --scope workspace

# Link a local folder while editing
gemini skills link ./run-social-media-campaign
```

Inside an active Gemini CLI session:
- `/skills list` confirms `run-social-media-campaign` is discovered.
- `/skills reload` picks up changes without restarting.
- `/skills enable run-social-media-campaign` or `/skills disable run-social-media-campaign` toggles it on or off.

### Option C: Upload to Claude.ai / Claude Desktop

Because `SKILL.md` uses only the standard Agent Skills frontmatter keys (`name` and `description`) with no vendor-only extensions, the same skill works directly on Claude.

1. Open [claude.ai](https://claude.ai) (or Claude Desktop) and go to **Settings > Capabilities**.
2. Enable **Code execution and file creation** (required for custom skills and for generating real `captions.docx`, `calendar.xlsx`, and `posts.zip` downloads).
3. Go to **Customize > Skills** (or your workspace Skills upload panel) and select **Upload a skill**.
4. Upload a **wrapped-folder `.zip` archive** where `run-social-media-campaign/` is the single top-level directory inside the archive (do not zip loose files at the root, and **omit `README.md` from inside the uploaded skill archive** per Anthropic's official guide; keep `README.md` at the repository level for human readers):

```text
run-social-media-campaign.zip
`-- run-social-media-campaign/
    |-- SKILL.md
    `-- references/
        |-- brand-profile-template.md
        |-- color-and-behavior-heuristics.md
        |-- copy-frameworks.md
        |-- deliverables-and-formats.md
        |-- narrative-prompt-blueprint.md
        |-- ongoing-campaign-workflows.md
        `-- visual-archetypes.md
```

5. Confirm `run-social-media-campaign` appears enabled.
   - Note on images in Claude: With **Code execution and file creation** enabled, Claude can generate downloadable `captions.docx`, `calendar.xlsx`, and `posts.zip` files directly. Because Claude does not include a built-in raster image generator by default, Phase 3 delivers full narrative prompts and metadata unless an image generation MCP tool is connected.

### Option D: Install Locally for Claude Code (CLI) and Other Agent Tools

Copy the `run-social-media-campaign` folder (containing `SKILL.md` and `references/`) into:

- **Claude Code global skill**: `~/.claude/skills/run-social-media-campaign/`
- **Claude Code project skill**: `.claude/skills/run-social-media-campaign/`
- **Claude Code plugin (optional)**: This repo includes a `.claude-plugin/plugin.json` manifest (with `author`, `license`, and `icon`) pointing `"skills": "./"` so it can be validated (`claude plugin validate .`) or installed on Claude Code 2.1.275+:

```bash
/plugin install run-social-media-campaign --marketplace ChamikaKarunarathna/run-social-media-campaign
```

Exclude `.claude-plugin/` when building standalone `.zip` uploads for Claude.ai or Gemini Apps.
- **Universal Agent Skills path** (Cursor, Codex, GitHub Copilot / VS Code, Gemini CLI, and other compatible tools): `.agents/skills/run-social-media-campaign/` or `~/.agents/skills/run-social-media-campaign/`

### Building One Universal `.zip` (Works on Both Claude.ai and Gemini Apps)

Always wrap the `run-social-media-campaign/` folder itself and exclude `.git`, `.claude-plugin`, hidden system files, and `README.md` (Anthropic's Claude Skills guide recommends keeping `README.md` outside the uploaded skill archive):

```bash
# macOS / Linux (run from the parent directory containing run-social-media-campaign/)
zip -r run-social-media-campaign.zip run-social-media-campaign \
  -x "*/.git/*" "*/.claude-plugin/*" "*/README.md" "*/.DS_Store" "*__MACOSX*" "*.pyc"
```

```powershell
# Windows PowerShell (run from the parent directory containing run-social-media-campaign\)
Add-Type -AssemblyName System.IO.Compression.FileSystem
$src = (Resolve-Path 'run-social-media-campaign').Path
$dst = Join-Path (Get-Location) 'run-social-media-campaign.zip'
$zip = [System.IO.Compression.ZipFile]::Open($dst, 'Create')
Get-ChildItem $src -Recurse -File | Where-Object { $_.FullName -notmatch '\\\.git\\' -and $_.FullName -notmatch '\\\.claude-plugin\\' -and $_.Name -notin '.DS_Store','README.md' } | ForEach-Object {
  $rel = 'run-social-media-campaign/' + ($_.FullName.Substring($src.Length + 1) -replace '\\', '/')
  [System.IO.Compression.ZipFileExtensions]::CreateEntryFromFile($zip, $_.FullName, $rel) | Out-Null
}
$zip.Dispose()
```

### Compatibility Summary

| Platform | Skill Upload / Install | `captions.docx`, `calendar.xlsx`, `posts.zip` | Generated Images |
| --- | --- | --- | --- |
| **Gemini Apps (Web)** | `Menu > Customize > Skills > Create > Upload` | Supported when code/file execution is active | Built-in image generation |
| **Gemini CLI** | `.gemini/skills/` or `~/.gemini/skills/` | Fallback to Markdown/CSV if tools disabled | Prompt-only unless image tool connected |
| **Claude.ai / Desktop** | `Settings > Capabilities` + Skills `.zip` upload | Supported with Code execution and file creation ON | Prompt-only unless image MCP tool connected |
| **Claude Code (CLI)** | `.claude/skills/` or `~/.claude/skills/` | Supported via local shell/tools | Prompt-only unless image MCP tool connected |
| **Plain AI Chat (No Skills)** | Paste the body of `SKILL.md` (below the second `---`) into Project/System Instructions | Depends on chat file tools | Depends on chat image tool |

---

## 4. How to Apply This Update

If you previously installed an older version of `run-social-media-campaign`:

1. **Gemini Apps (Web)**:
   - Go to [gemini.google.com](https://gemini.google.com) and open **Menu > Customize > Skills**.
   - Find the existing `run-social-media-campaign` entry and remove or replace it so only one copy exists.
   - Select **Create > Upload** and upload the updated `run-social-media-campaign` folder (or clean `.zip` archive including `SKILL.md`, `README.md`, and `references/`).
   - Start a fresh chat to activate the updated visual archetype, narrative prompt, and deliverables workflow.
2. **Gemini CLI (Local)**:
   - Replace `SKILL.md`, `README.md`, and the `references/` subfolder inside `.gemini/skills/run-social-media-campaign/` or `~/.gemini/skills/run-social-media-campaign/` (if using `gemini skills link`, updating the source folder takes effect automatically).
   - Run `/skills reload` in your active Gemini CLI session, then `/skills list` to verify the updated skill description.
3. **Claude.ai / Claude Desktop**:
   - Open Skills management, remove or replace the old `run-social-media-campaign` entry, and upload the newly built wrapped-folder `.zip`.
   - Start a new chat so the updated instructions load cleanly.
4. **Claude Code (Local)**:
   - Replace `SKILL.md`, `README.md`, and `references/` inside `.claude/skills/run-social-media-campaign/` or `~/.claude/skills/run-social-media-campaign/` and start a new session.

---

## 5. Activation and Usage

- **Explicit invocation**: Type `/` in Gemini or Claude Code chat to select `run-social-media-campaign`, or type `@run-social-media-campaign` in Gemini chat. On Claude.ai, you can mention the skill name or describe your campaign task directly.
- **Automatic triggering**: When enabled, the host AI reads the `description` metadata and can auto-trigger on matching requests (campaign planning, calendars with posting times, visual prompt systems, behavioral messaging, color psychology, or English/Sinhala promotional posts).
- **Selective loading**: The agent reads only the needed file in `references/` (`brand-profile-template.md`, `copy-frameworks.md`, `deliverables-and-formats.md`, `visual-archetypes.md`, `narrative-prompt-blueprint.md`, `color-and-behavior-heuristics.md`, or `ongoing-campaign-workflows.md`) rather than dumping large libraries into context.
- **Persistent brand profile tip**: Copy `references/brand-profile-template.md` to `references/brand-profile.md` (or `voice.md`), fill it in once, and include it in your skill folder or attach it in chat so repeat discovery questions are skipped across campaigns.

---

## 6. Configurable Preferences

State any override in your opening prompt or during Phase 1. Built-in defaults reset cleanly in each new chat.

| Preference | Default Value | How to Override in Chat |
| --- | --- | --- |
| Emoji usage | Sparing in social media captions (1 to 3 relevant emojis where appropriate; none in headings, prompts, or metadata) | Say: "No emojis anywhere" for strict formal copy, or "Max 1 emoji per LinkedIn post." |
| Punctuation style (em dashes) | Disabled (no em dashes or en dashes; commas and full stops only) | Say: "Em dashes are fine for this campaign." |
| Language selection | English | Say: "Write all captions in Sinhala" or "Provide bilingual English and Sinhala captions." |
| Brand color palette and precedence | User hex codes and uploaded logo take precedence over generic color cues (60/30/10 balance inside brand palette first) | Share hex codes: "Use background `#F5EDE4`, primary `#2C1A1D`, and accent `#6B8E6E` strictly." |
| Color psychology and accessibility | Practical heuristics with contrast checks (target AA `4.5:1` / `3:1`) and colorblind-safe pairing cues | Say: "Keep all graphics monochrome using `#111111` and `#FFFFFF` only." |
| Visual archetypes and One Idea Principle | Auto-routed by goal across the 6 niche design modules | Say: "Use only Minimalist and Editorial archetypes for this launch." |
| Copywriting frameworks and scorer | Picks one framework (`PAS`, `AIDA`, `BAB`, `STAR`, or Two-Line Contrast Hook) and runs the 10-point Pre-Publish Post Scorer (revises drafts below 8/10) | Say: "Use `PAS` for all pain-point posts" or "Flag any draft below 9/10." |
| Anti-AI-Slop Banned Phrase Guard | Enabled (blocks cliche openers, hype buzzwords, fake urgency, empty superlatives, and AI structural tics across captions, hooks, comments, and scripts; merges custom `Banned Words` from `brand-profile.md`) | Add brand-specific words to ban, such as: "Ban the words affordable, luxury, and curated." |
| Carousel and video scripts | Uses slide-by-slide scripts for carousels and timed hook/beat scripts for Reels, TikTok, and Shorts | Specify slide count or duration (for example, "5-slide carousel" or "20-second Reel"). |
| Pinned comments and hook variants | Includes a Pinned Comment per post and 2 to 3 hook variants for priority/promo slots | Say: "Skip pinned comments" or "Provide one hook per post only." |
| Content Matrix and repurposing | Optional Pillars x Formats matrix in Phase 2; paste one existing asset to trigger Repurposing Mode | Say: "Start with a 20-idea Content Matrix" or "Repurpose this blog post across LinkedIn, Instagram, and WhatsApp." |
| Prompt structure | Narrative image prompt plus compact YAML metadata block and anti-pattern guards | Say: "Keep metadata brief and focus on soft natural indoor lighting." |
| Behavioral analysis depth | Included (motivation, friction, trust signals, decision triggers, cultural context including Sri Lankan norms when relevant) | Say: "Focus mainly on social proof and convenience triggers." |
| Target social media platforms | Asked during Phase 1 (none assumed) | Name them upfront: "Target Instagram, Facebook, and WhatsApp Status only." |
| Campaign period, cadence, and time zone | Asked during Phase 1; exact `Scheduled Time` assigned in Phase 2 | Say: "14 days from January 5 to January 18, Asia/Colombo IST (+05:30), 5 posts per week." |
| Calendar tracking columns | 10 core columns plus 4 optional columns (`Behavioral Trigger`, `Color Role/Palette`, `Hook Angle`, `Visual Archetype`) | Say: "Give me a compact 10-column calendar without the optional tracking columns." |
| Export deliverables | Markdown table plus `captions.docx`, `calendar.xlsx` (with `Scheduled Time`), and `posts.zip`; optional `.csv` on request | Say: "Also include a CSV file", "Export CSV only", or "Skip `posts.zip`." |
| Visual aspect ratios | Platform defaults (`4:5` feed, `1:1` square, `9:16` stories/reels, `16:9` landscape) | Say: "Generate all static posts in `1:1` square format." |
| Sinhala text inside images | Clean visuals with minimal text; full Sinhala copy in captions | Say: "Keep all generated images text-free except our logo." |
| Generation batching | All slots for 10 or fewer posts; optional weekly batching above 10 | Say: "Generate Week 1 posts and images first for review." |

---

## 7. Best Practices and Quick-Start Example

### Helpful Business Inputs Checklist

- [ ] Short business overview (what you sell, location, hours, and unique selling points)
- [ ] Menu, product catalog, service list, or current pricing sheet
- [ ] Active offers, seasonal bundles, discount codes, or launch dates
- [ ] Official logo file (high-resolution PNG with transparent background preferred)
- [ ] Brand color palette (exact hex codes) and typography direction
- [ ] Firsthand customer notes (common hesitations, top questions, real reviews or trust signals)
- [ ] 1 to 3 reference photos or past high-performing posts for Content Remix and Pattern Match
- [ ] Website, ordering, booking link, or WhatsApp/phone details for CTAs

### Ready-to-Use Starter Prompt

```text
@run-social-media-campaign

I want to plan and create a social media campaign for my business. I have attached our [menu/product catalog], [logo file], [product photo], and [sample past posts].

Here is a quick overview:
- Business name and type: [for example, Ceylon Brew Cafe, specialty coffee and bakery in Colombo]
- Objective: [for example, increase weekend walk-in customers and takeaway pre-orders]
- Audience notes: [for example, Colombo young professionals and families; hesitations are parking and wait times; trust signals are fresh daily bakes and Google reviews]
- Target platforms: [for example, Instagram and Facebook]
- Campaign period and time zone: [for example, 14 days from January 5 to January 18, Asia/Colombo IST (+05:30)]
- Brand colors: [for example, background #F5EDE4, primary #2C1A1D, accent #6B8E6E]
- Logo rule: [for example, place the attached logo in the top-right corner with clear padding]
- Preferences: [Keep default sparing caption emojis and no em dashes. Write bilingual English and Sinhala captions. Use modern visual archetypes with narrative prompts and metadata. Include all 4 optional tracking columns. Deliver Markdown table, captions.docx, calendar.xlsx with Scheduled Time, posts.zip, and CSV.]

Please analyze the attached materials first, then start the Phase 1 interview with 2 to 3 focused questions.
```

---

## 8. Quick Troubleshooting

- **Skill does not trigger automatically**: Invoke it directly with `/` or `@run-social-media-campaign` (where supported), and confirm it is enabled in Gemini (**Menu > Customize > Skills**), Gemini CLI (`/skills list`), or Claude (**Settings > Capabilities** and Skills).
- **Claude.ai `.zip` upload error**: Make sure the `.zip` wraps `run-social-media-campaign/` as a single top-level directory (not loose files), that the folder name matches `name: run-social-media-campaign` exactly, that `SKILL.md` is capitalized and inside that folder, and that **Code execution and file creation** is turned on under **Settings > Capabilities**.
- **Old instructions still appear**: Remove duplicate skill entries, start a fresh chat in Gemini Apps or Claude.ai, or run `/skills reload` in Gemini CLI.
- **Reference files were not loaded**: Confirm `references/` sits beside `SKILL.md` inside `run-social-media-campaign/`; if you uploaded only `SKILL.md`, inline fallback rules still work seamlessly.
- **Upload fails on `.zip`**: Verify total size is lean (well under platform limits such as 100 MB on Gemini Apps and file count limits such as 100 files on Gemini / 200 on Claude), remove `.DS_Store` or `__MACOSX` files, avoid script files, and on Gemini Apps try uploading the uncompressed folder directly.
- **Sinhala text looks garbled in Word, Excel, or CSV**: Select a Sinhala-capable font (such as Noto Sans Sinhala or Nirmala UI) in Word or Excel. For optional `.csv` files in Excel, use **Data > Get Data > From File > From Text/CSV**, pick **65001: Unicode (UTF-8)**, and load (or import directly into Google Sheets).
- **Downloads or images could not be generated**: Real `.docx`, `.xlsx`, `.zip`, and `.png` files require active file/code execution and image generation tools. In Claude without an image MCP server (or text-only sessions), the skill notes the limitation honestly and delivers complete prompts, metadata, copy, and UTF-8 CSV data instead.
