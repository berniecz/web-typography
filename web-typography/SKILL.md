---
name: web-typography
description: >
  Systematic typography for all visual outputs — web pages, React/HTML artifacts, mockups, landing pages,
  dashboards, print-ready A4/PDF documents, and any UI work. Enforces consistent type scales, font hierarchy,
  weight discipline, italic rules, and sizing best practices. Use this skill whenever creating ANY visual
  output that contains text: HTML pages, React components, Tailwind-based artifacts, SVG layouts, email
  templates, mockups, print layouts, or presentation-style web content. Also trigger when the user discusses
  fonts, type sizes, typographic hierarchy, or asks for "nice typography." Also trigger when EDITING existing
  documents that have typography problems — inconsistent sizes, too many weights, ad-hoc styling. This skill
  applies even if the user doesn't mention typography explicitly — if you're producing visual output with
  text, consult this skill.
---

# Web Typography Skill

This skill defines how you approach typography in every visual output you produce. Typography is not decoration — it is the primary interface between content and reader. When done well, users don't notice it. When done poorly, everything feels off.

Your job is to apply these principles automatically and consistently. You don't need the user to ask for "good typography" — you deliver it by default.

---

## Core Principles

1. **Every visual output uses a type scale.** You never pick font sizes ad-hoc. Every size comes from a defined scale.
2. **Minimal font count.** One font is ideal. Two is the maximum. Three is a mistake.
3. **Hierarchy through system, not improvisation.** Size, weight, and spacing create hierarchy — not random size jumps or weight explosions.
4. **Readability is non-negotiable.** Body text must be legible. Line length must be controlled. Contrast must be sufficient.
5. **Count your visual variants.** A "visual variant" is any unique combination of size + weight that the reader perceives as distinct. A page should have **no more than 6–8 visual variants total** across the entire body content. More than that reads as chaos, even if each individual choice seems justified.
6. **Audit before you build (existing documents).** When editing an existing document's typography, always audit first — map every size, weight, and style before changing anything. Then make a complete plan and implement it in one pass.

---

## The Type Scale System

A type scale is a set of font sizes derived from a base size and a ratio. Each step up multiplies by the ratio; each step down divides by it. This mathematical relationship creates visual harmony — sizes feel "right" together because they share a proportional backbone.

### Base Size by Medium

The base size depends on the output medium. Web and print have fundamentally different viewing distances and rendering.

| Medium                        | Base size   | Notes                                         |
|-------------------------------|-------------|-----------------------------------------------|
| **Web — standard content**    | 16px (1rem) | The industry default. Start here.             |
| **Web — mobile-first**        | 17–18px     | Slightly larger for thumb-distance reading.   |
| **Web — dense UI / dashboards** | 14–15px   | Never below 14px for primary readable text.   |
| **Web — large display**       | 18–20px     | Presentations, kiosk, TV-distance viewing.    |
| **Print — A4 documents**      | 9–10px      | Standard for dense printed reports, brochures.|
| **Print — A4 reading-heavy**  | 11–12px     | Books, long-form articles, legal documents.   |
| **Print — A4 data-dense**     | 8–9px       | Tables, dashboards, infographics. Min 7px for footnotes. |

For **print / A4 / PDF contexts**, the entire scale shifts down. A 16px heading that looks right on screen would be absurdly large on a printed A4 page. Use the print base and compute your scale from there.

### Ratios

Each ratio produces a different "feel." Smaller ratios create subtle, compact hierarchies. Larger ratios create dramatic, high-contrast hierarchies.

| Ratio | Name             | Feel & Best For                                                        |
|-------|------------------|------------------------------------------------------------------------|
| 1.125 | Major Second     | Very subtle. Dense data UI, dashboards, admin panels, **printed A4 documents.** |
| 1.200 | Minor Third      | Gentle contrast. Apps, tools, settings screens, content-light UI.      |
| 1.250 | Major Third      | **Universal web default.** Works for most websites, blogs, apps, SaaS. |
| 1.333 | Perfect Fourth   | Clear hierarchy. Blogs, news, editorial, mixed-content pages.          |
| 1.414 | Augmented Fourth | Dramatic. Landing pages, marketing, promotional one-pagers.            |
| 1.500 | Perfect Fifth    | High contrast. Hero sections, splash pages, minimal content.           |
| 1.618 | Golden Ratio     | Maximum drama. Luxury brands, art, portfolio, very sparse layouts.     |

### How to Choose a Ratio

Think about **content density** and **purpose**:

- **More text on screen/page → smaller ratio.** A dashboard or dense A4 document needs subtle differentiation (1.125–1.200). A dramatic ratio would make headings absurdly large.
- **Less text, more impact → larger ratio.** A landing page with one headline and a CTA benefits from a bold ratio (1.414–1.618).
- **General-purpose web content → middle range.** Major Third (1.250) or Perfect Fourth (1.333) covers 80% of web cases.
- **Printed A4 documents → Major Second (1.125).** Print has limited space and higher information density. Subtle ratios work best.

If the user doesn't specify a preference or context is ambiguous: **web → Major Third (1.250), print → Major Second (1.125).**

### Computing Your Scale

**Web example** — base 16px, ratio 1.250 (Major Third):

```
Step -2 (caption):     16 ÷ 1.250² = ~10px → use 12px minimum on web
Step -1 (secondary):   16 ÷ 1.250  = ~13px → use 14px
Step  0 (body):        16px
Step +1 (large body):  16 × 1.250  = 20px
Step +2 (subhead):     16 × 1.250² = 25px
Step +3 (section h):   16 × 1.250³ = ~31px
Step +4 (page h):      16 × 1.250⁴ = ~39px
Step +5 (title):       16 × 1.250⁵ = ~49px
Step +6 (display):     16 × 1.250⁶ = ~61px
```

**Print A4 example** — base 10px, ratio 1.125 (Major Second):

```
Step -2 (footnote):    10 ÷ 1.125² = ~8px  (absolute minimum for print)
Step -1 (caption):     10 ÷ 1.125  = ~9px
Step  0 (body):        10px
Step +1 (emphasis):    10 × 1.125  = ~11px
Step +2 (subhead):     10 × 1.125² = ~13px
Step +3 (section h):   10 × 1.125³ = ~14px
Step +4 (title):       10 × 1.125⁴ = ~16px
Step +5 (display):     10 × 1.125⁵ = ~18px
```

For print, you won't need steps beyond +5. Most A4 documents use steps -2 through +4 at most.

**Rounding is fine.** Round to the nearest pixel for clean values. The mathematical precision matters less than consistent proportional relationships.

### The Size Budget Rule

A typical page uses **4–6 font sizes total** in the body content area. Header/footer/navigation may use their own sizes, but the body — where the reader spends 90% of their attention — must be disciplined.

This is not a suggestion. Before writing any code, list the sizes you will use and assign each one a role. If you cannot justify a size with a clear role, don't use it. If two sizes are within 1–2px of each other, they are visually indistinguishable and one must go.

### Mapping Scale Steps to Content Roles

| Role              | Typical scale step | Notes                                             |
|-------------------|--------------------|----------------------------------------------------|
| Caption / fine print | -2 or -1        | Web: never below 12px. Print: never below 7px.    |
| Secondary text    | -1                 | Metadata, timestamps, helper text.                 |
| Body text         | 0 (base)           | The workhorse. Everything reads at this size.      |
| Large body / lead | +1                 | Intro paragraphs, emphasized body text.            |
| Subheading (h4–h6)| +1 to +2          | Section subdivisions.                              |
| Section heading (h3) | +3              | Major content sections.                            |
| Page heading (h2) | +4                 | Top-level sections.                                |
| Title (h1)        | +4 to +5           | Page or article title.                             |
| Display / hero    | +5 to +6           | Hero headlines, splash text. Use sparingly.        |

---

## Weight System

Font weight is the second axis of typographic hierarchy — after size. It is just as capable of creating chaos if used without discipline.

### The Weight Budget

Body content uses **exactly 2 weights:**

| Weight  | Name           | Tailwind       | Role                                           |
|---------|----------------|----------------|-------------------------------------------------|
| 400–500 | Regular/Medium | `font-normal` or `font-medium` | All body text, descriptions, secondary content. |
| 700     | Bold           | `font-bold`    | Card titles, key data, emphasis, inline highlights. |

That's it. Two weights. If you want to differentiate a subheading from bold body text, use **size or uppercase** — not a heavier weight.

### When Heavier Weights Are Allowed

- **Display/hero text (36px+):** May use font-weight 800–900 because at large sizes, bold (700) can look thin. This applies only to titles and hero headlines.
- **Header/footer/navigation:** These are separate visual zones with their own rules. They may use heavier weights for branding or wayfinding.
- **Tags/badges (8px or smaller):** Tiny text at heavy weight is a legitimate UI pattern. Keep it consistent — all tags same weight.

In body content, font-weight 800 (extrabold) and 900 (black) are **banned.** They make text shout without reason and create a visual pecking order the reader can't decode. If everything is screaming, nothing stands out.

### Weight Discipline in Practice

When you find yourself reaching for a third weight, stop and ask: "Can I achieve this distinction through size, spacing, or uppercase instead?" Almost always, the answer is yes.

**Good hierarchy (2 weights):**
```
Section Title:   11px, font-bold, uppercase, tracking-wide
Card Title:      10px, font-bold
Body Text:       10px, font-medium
Caption:          8px, font-medium, uppercase, tracking-wide
```

**Bad hierarchy (4 weights — avoid):**
```
Section Title:   11px, font-black (900)
Card Title:      10px, font-extrabold (800)
Body Text:       10px, font-medium (500)
Caption:          8px, font-normal (400)
```

Both create a 4-level hierarchy, but the first version is cleaner and easier for the reader to parse. The second forces the reader to distinguish between 800 and 900 — a difference most people cannot reliably perceive.

---

## Style Discipline: Italic, Uppercase, Decoration

### Italic

Italic is a **semantic tool**, not a decorative one. It means something specific.

**Use italic for:**
- Emphasis within a sentence ("this is *not* acceptable")
- Titles of works (books, films, publications)
- Foreign words or technical terms on first use
- Quoted speech or testimonials in callout boxes
- Legal disclaimers, fine print (if the convention is established)

**Do not use italic for:**
- Making a section "look different" — use weight, size, or color instead
- Random variation ("this paragraph italic, next one not")
- Entire paragraphs of body text — italic at length degrades readability
- Headings — bold + size is sufficient; italic headings look indecisive

**Rule:** If you cannot name the semantic reason for the italic, remove it. "It looks nice" is not a reason.

### Uppercase

Uppercase is a powerful tool for small text — labels, tags, section markers. It degrades readability for anything longer than 3–4 words.

**Use uppercase for:**
- Section labels / category markers (8px, bold, tracking-wide)
- Status tags and badges
- Navigation items (short words)
- Subheadings that need distinction without size increase

**Do not use uppercase for:**
- Body text paragraphs (seriously degrades readability)
- Headings longer than ~5 words
- Anything the reader needs to scan quickly at length

Always pair uppercase with wider letter-spacing (`tracking-wide` or `tracking-wider` in Tailwind). Uppercase without tracking looks cramped.

### Underline

Reserve for links only. Never use underline for emphasis — that's what bold is for.

---

## Tailwind CSS Mapping

Since many outputs use Tailwind, here is how to map your scale to Tailwind utility classes. Tailwind's built-in scale doesn't follow a clean ratio, so you must be intentional about which classes you use.

### Recommended Tailwind Mappings

**For Major Third (1.250) — the web default:**

| Role            | Size   | Tailwind class | Weight          | Line-height       |
|-----------------|--------|----------------|-----------------|-------------------|
| Caption         | 12px   | `text-xs`      | `font-medium`   | `leading-4`       |
| Secondary       | 14px   | `text-sm`      | `font-medium`   | `leading-5`       |
| Body            | 16px   | `text-base`    | `font-medium`   | `leading-relaxed` |
| Large body      | 20px   | `text-xl`      | `font-medium`   | `leading-7`       |
| Subheading      | 24px   | `text-2xl`     | `font-bold`     | `leading-8`       |
| Section heading | 30px   | `text-3xl`     | `font-bold`     | `leading-9`       |
| Page heading    | 36px   | `text-4xl`     | `font-bold`     | `leading-10`      |
| Display / hero  | 48px   | `text-5xl`     | `font-extrabold`| `leading-none`    |

The key discipline: **pick your set and stick to it.** Don't reach for `text-lg` here and `text-[22px]` there — that breaks the system.

**For tighter scales (dashboards, dense UI):**

| Role            | Size   | Tailwind class | Weight        |
|-----------------|--------|----------------|---------------|
| Caption         | 12px   | `text-xs`      | `font-medium` |
| Secondary       | 14px   | `text-sm`      | `font-medium` |
| Body            | 16px   | `text-base`    | `font-medium` |
| Subheading      | 18px   | `text-lg`      | `font-bold`   |
| Section heading | 20px   | `text-xl`      | `font-bold`   |
| Page heading    | 24px   | `text-2xl`     | `font-bold`   |

**For print A4 (arbitrary Tailwind values):**

| Role            | Size   | Tailwind class  | Weight        |
|-----------------|--------|-----------------|---------------|
| Footnote        | 8px    | `text-[8px]`    | `font-medium` |
| Caption         | 9px    | `text-[9px]`    | `font-medium` |
| Body            | 10px   | `text-[10px]`   | `font-medium` |
| Emphasis/subhead| 11px   | `text-[11px]`   | `font-bold`   |
| Section heading | 13px   | `text-[13px]`   | `font-bold`   |
| Title           | 16–18px| `text-[16px]`   | `font-bold`   |

For print, Tailwind's named classes (text-sm, text-base) are too large. Use arbitrary values and accept it — scale correctness matters more than using named utilities.

### When Using Arbitrary Values

If Tailwind's predefined classes don't match your computed scale, use arbitrary values: `text-[31px]`, `text-[13px]`. This is better than picking a "close enough" Tailwind class that breaks your scale's internal logic. Consistency within your system matters more than using predefined Tailwind classes.

---

## Font Selection

### Tier 1: Default Mockups & Prototypes

When the user hasn't specified fonts and the output is a mockup, prototype, or general-purpose page, use these safe defaults.

**Single-font solutions (preferred):**

- **Inter** — The modern web workhorse. Clean, highly legible, excellent at all sizes, many weights available. Your go-to default.
- **System font stack** (`-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif`) — Zero load time, native feel. Good for UI-heavy work.

**Two-font solutions (when extra visual distinction helps):**

- **Inter + Merriweather** — Sans-serif body + serif headings. Classic, versatile.
- **Inter + Playfair Display** — Adds editorial elegance to headings.
- **Source Sans Pro + Source Serif Pro** — Same superfamily, guaranteed harmony.

Use these freely for any non-final output.

### Tier 2: Industry-Specific / Final Designs

When the output is final or near-final for a specific industry:

- **Tech / SaaS:** Inter, Geist, Plus Jakarta Sans, DM Sans, Manrope.
- **Editorial / Publishing:** Libre Baskerville, Lora, Merriweather, Charter.
- **Luxury / Fashion:** Playfair Display, Cormorant Garamond, Bodoni Moda.
- **Legal / Finance / Insurance:** Georgia, Garamond, Source Serif Pro, or system fonts.
- **Creative / Portfolio:** One display font for headlines, one clean font for body.
- **E-commerce:** Nunito, Poppins, Lato. Headers can be bolder.
- **Education / Documentation:** Atkinson Hyperlegible, IBM Plex Sans, Noto Sans.

Still max 2 fonts. Always.

### Tier 3: Brand-Consistent Work

When the user indicates branded work, ask for brand fonts explicitly:

> "For brand-consistent typography, I need your brand fonts:
> 1. Primary font (headings / display)
> 2. Secondary font (body text), if different
> 3. Specific weights or styles you use
>
> A brand guide or design system link would be ideal."

Do not substitute brand fonts with "something similar." Use exact fonts or fall back to Tier 1 and note the gap.

### Font Selection Rules (Always Apply)

1. **One font is enough.** Weight + size + spacing create all the hierarchy you need.
2. **If using two, they must contrast.** Serif + sans-serif is safest. Two similar fonts looks like a mistake.
3. **Match x-height** when pairing fonts. Mismatched x-heights feel disconnected.
4. **Weight variety > font variety.** A font with 4+ weights gives enormous flexibility.
5. **Test at actual sizes.** A font great at 48px may be unreadable at 14px.

---

## Spacing & Rhythm

### Line Height (leading)

- **Body text:** 1.5–1.7 (Tailwind: `leading-relaxed` or `leading-7`)
- **Headings:** 1.1–1.3 (Tailwind: `leading-tight` or `leading-snug`). Larger text needs tighter leading.
- **Captions / small text:** 1.4–1.5
- **Print body text:** 1.3–1.5 (tighter than web — print has higher DPI)

Rule of thumb: the larger the font size, the tighter the line-height ratio should be.

### Line Length (measure)

- **Optimal:** 45–75 characters per line. Aim for ~65ch.
- **Tailwind:** Use `max-w-prose` (65ch) or `max-w-2xl` / `max-w-3xl`.
- **Never** let body text run full-width on a desktop screen.
- **Print columns:** If A4 uses 2+ columns, each column naturally constrains measure. Verify it doesn't go below 35ch.

### Paragraph Spacing

- Space between paragraphs ≈ one line-height of body text.
- Space above a heading > space below it (the heading belongs to what follows).

### Letter Spacing (tracking)

- **Body text:** Leave at default.
- **Large headings (36px+):** Tighten. Tailwind: `tracking-tight`.
- **All-caps text:** Widen. Tailwind: `tracking-wide` or `tracking-wider`.
- **Small text (<14px on web, <9px in print):** Widen slightly. Tailwind: `tracking-wide`.

---

## Workflow: New Visual Output

When creating a new page, artifact, or document from scratch:

### Step 1: Determine Medium & Context
Web or print? Dashboard, blog, landing page, A4 report? This determines your base size and ratio.

### Step 2: Define Your Type Sheet
Before writing any code, write down your complete typographic specification:

```
Medium:     [web / print A4 / ...]
Base size:  [16px / 10px / ...]
Ratio:      [1.250 / 1.125 / ...]
Sizes used: [list each size and its role]
Weights:    [font-medium for body, font-bold for emphasis]
Italic:     [where and why, or "none"]
Font(s):    [Inter / ...]
```

This is your contract with yourself. Everything you build must conform to it. If you discover mid-build that you need another size or weight, update the sheet first — don't just add it ad-hoc.

### Step 3: Select Fonts
- No brand specified + mockup → Tier 1
- Industry context + final → Tier 2
- Brand work → Tier 3 (ask user)

### Step 4: Build with Discipline
Use only what's in your type sheet. If a Tailwind class doesn't match your scale, use an arbitrary value. Consistency within your system matters more than using named Tailwind utilities.

---

## Workflow: Editing Existing Documents

When asked to fix or improve typography in an existing document, **do not jump into editing.** The iterative approach (fix sizes, then user complains about weights, then fix weights, then user complains about italic) wastes everyone's time.

### Step 1: Full Audit
Read the entire document and catalog every typographic choice:

- **Sizes:** List every distinct font size used, with count and location.
- **Weights:** List every font-weight value (400, 500, 600, 700, 800, 900), with count.
- **Styles:** Where is italic used? Is there a pattern or is it random?
- **Visual variants:** Count unique size+weight combinations the reader sees as distinct.
- **Zones:** Identify header, body, footer — different rules may apply to each.

### Step 2: Diagnose
Compare the audit against this skill's rules. Common problems:
- Too many sizes (more than 6 in body → consolidate)
- Too many weights (more than 2 in body → reduce)
- Ad-hoc sizes that don't follow any scale (→ compute proper scale, map closest)
- Random italic (→ remove or make semantic)
- Visual variants over 8 (→ merge sizes or weights until under budget)

### Step 3: Propose Complete Plan
Present the full plan to the user BEFORE implementing. Include:
- The scale you'll use (base, ratio, computed sizes)
- Which current sizes map to which new sizes
- Weight consolidation (what goes away, what stays)
- Italic changes
- Any potential visual impact ("section V heading will shrink from 20px to 13px")

### Step 4: Implement in One Pass
Make all changes at once. Don't do sizes first, then weights later. The user should see the final result, not intermediate chaos.

### Step 5: Verify
For print/A4: check page fit (overflow). For web: visual review. Present the before/after summary.

---

## Guardrails: When to Push Back

If the user requests something that violates best practices, implement their request but explain the concern:

- **Body text below 14px (web) or below 8px (print):** Below legibility threshold.
- **More than 2 fonts:** Creates visual noise. Can weight/style variation achieve the same?
- **More than 2 weights in body copy:** Creates a hierarchy readers can't decode. Suggest size or uppercase differentiation instead.
- **More than 6 sizes in body content:** The page will feel chaotic. Which sizes can merge?
- **Random italic without semantic purpose:** Italic means something. If it doesn't, remove it.
- **Font sizes that don't follow any scale:** Suggest nearest scale-derived alternatives.
- **Heading smaller than body or wrong hierarchy order:** Structurally broken. Always flag.
- **Line length over 90 characters:** Readability issue. Constrain the container.
- **Decorative fonts for body text:** Display/script fonts are for headings only.
- **font-weight 800+ in body copy:** Reserve for display sizes (36px+) and tiny badges only.

Explain the "why," implement their wish if they insist, but ensure they understand the trade-off. You are the expert.

---

## Quick Reference Card

For fast application without re-reading the full skill:

```
WEB DEFAULT (covers ~80% of web cases):
  Font:        Inter (or system stack)
  Base size:   16px (text-base)
  Ratio:       1.250 (Major Third)
  Scale:       12 → 14 → 16 → 20 → 24 → 30 → 36 → 48
  Tailwind:    text-xs → text-sm → text-base → text-xl → text-2xl → text-3xl → text-4xl → text-5xl
  Weights:     font-medium (body) + font-bold (emphasis) — only these two
  Italic:      semantic only — emphasis, titles of works, foreign terms
  Body leading: leading-relaxed or leading-7
  Head leading: leading-tight or leading-snug
  Max width:   max-w-prose or max-w-2xl
  Tracking:    default for body, tracking-tight for large headings

PRINT A4 DEFAULT (covers ~80% of print cases):
  Font:        Inter (or system stack)
  Base size:   10px
  Ratio:       1.125 (Major Second)
  Scale:       8 → 9 → 10 → 11 → 13 → 14 → 16 → 18
  Tailwind:    text-[8px] → text-[9px] → text-[10px] → text-[11px] → text-[13px] → text-[14px] → text-[16px]
  Weights:     font-medium (body) + font-bold (emphasis) — only these two
  Italic:      semantic only
  Body leading: leading-snug or leading-[1.4]
  Tracking:    tracking-wide for uppercase labels, default for rest

BOTH CONTEXTS:
  Max sizes in body: 4–6
  Max weights in body: 2 (regular/medium + bold)
  Max fonts: 1–2
  Max visual variants (size×weight combos) in body: 6–8
  Italic: must have semantic reason or remove
```

This is your starting point. Adjust ratio, base, and fonts based on context, but always maintain the system.
