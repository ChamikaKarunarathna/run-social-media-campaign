# Additional Format Templates and Deliverables Specification

Load this file selectively during Phase 3 (when a slot is a Carousel or Short-Form Video / Reels / TikTok / Shorts) and during Phase 4 (when generating the downloadable deliverables bundle).

## 1. Carousel Slide-by-Slide Script Template

Keep one idea per slide, consistent aspect ratio (`4:5` or `1:1`), and consistent 60/30/10 brand palette continuity across all slides:

```markdown
**Carousel Slide Script ([N] Slides, Consistent [4:5 | 1:1]):**
- **Slide 1 (Hook Cover)**: [Headline under 10 words] | Visual cue: [Hero anchor, swipe prompt, brand mark]
- **Slide 2 to [N-1] (One Point per Slide)**: [Short headline] + [1 concise supporting line] | Visual cue: [Grid/icon/photo detail with 20 to 30% open space]
- **Slide [N] (CTA Slide)**: [Single-minded CTA and contact/link or placeholder] | Visual cue: [Clean accent pill + logo lock]
```

## 2. Short-Form Video / Reels Script Template

Use for Instagram Reels, TikTok, and YouTube Shorts slots:

```markdown
**Short-Form Video Script ([Duration, e.g., 15 to 30 sec], 9:16):**
- **0 to 3 sec (Visual + Spoken Hook)**: [First frame motion/subject] | Spoken: [Short hook line] | On-screen text: [Minimal high-contrast label]
- **3 to [End-4] sec (Paced Beats)**:
  - Beat 1: [Visual/B-roll cue] | Spoken: [Line] | On-screen text: [Cue]
  - Beat 2: [Visual/B-roll cue] | Spoken: [Line] | On-screen text: [Cue]
- **Closing Beat (Single-Minded CTA)**: [Final shot] | Spoken + text: [One clear action]
- **Sinhala / Bilingual Spoken Note**: [Natural conversational phrasing and pacing; keep generated cover graphic text minimal/English-only if glyph distortion risk exists]
- **9:16 Cover Frame**: [Include Prompt Component Metadata and Narrative Image Prompt for the cover image]
```

## 3. Detailed Phase 4 Deliverables Specification

### A. `captions.docx` (Microsoft Word / Google Docs)
- Header block: business name, campaign dates, time zone, language, brand palette, and active defaults or overrides.
- One structured section per post ordered chronologically by `Date` and `Scheduled Time`.
- Include: schedule metadata, `Visual Archetype`, `Copywriting Framework`, Attention Plan, Color Psychology and Accessibility Mapping, Content Remix note, full Caption (preserving `English:` and `Sinhala:` paragraph separation if bilingual), Carousel or Video Script (when applicable), CTA, Hashtags, Pinned Comment, Multi-Variant Hook Options (priority slots), Pre-Publish Post Score, Prompt Metadata, and Narrative Image Prompt.
- Unicode-safe font support (for example, `Noto Sans Sinhala` or `Nirmala UI` fallback when Sinhala text is included).
- Fallback if `.docx` generation is unavailable: state the limitation clearly and output copy formatted to paste into Word or Google Docs.

### B. `calendar.xlsx` (Excel Workbook)
- Primary sheet named `Content Calendar` with the exact active columns in order:
  - Core (10): `Date`, `Day`, `Scheduled Time`, `Platform`, `Content Pillar`, `Post Format`, `Visual Reference/File`, `Caption`, `CTA`, `Status`
  - Optional tracking (4): `Behavioral Trigger`, `Color Role/Palette`, `Hook Angle`, `Visual Archetype`
- Formatting: bold styled header row, frozen top row, auto-filter enabled, text wrapping on `Caption`, `CTA`, and `Color Role/Palette`, comfortable column widths, top vertical alignment, and Unicode-safe Sinhala font support.
- Optional second sheet named `Campaign Summary`: objectives, behavioral drivers, dates, time zone, total posts, pillar percentages/rationales/archetypes, platforms, KPIs, and active overrides.
- Strict 1-to-1 parity across Phase 3 posts, the Markdown table, `captions.docx`, and `calendar.xlsx`.
- Optional CSV (`content-calendar-[business-slug].csv`): UTF-8 RFC 4180 format (BOM when supported for Excel Sinhala display), identical headers, double quotes around fields with commas/newlines/quotes, internal quotes doubled (`""`). State clearly if `calendar.xlsx` could not be created.

### C. `posts.zip` (Downloadable Post Archive)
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
- Save every `post.txt` in UTF-8 encoding and match image filenames verbatim to `Visual Reference/File`.
- Exclude hidden system files (`.DS_Store`, `__MACOSX`), temporary files, and fake placeholder images.
- Fallback if `.zip` bundling is unavailable: state that clearly and list each generated file individually.
