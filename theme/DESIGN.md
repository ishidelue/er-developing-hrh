# 宏仁醫院 急診醫學科 — Design Reference（設計參考文件）

Theme extracted from the ER Development Roadmap demo site (`index.html`).
Use this folder as the single source of truth when building new pages for the HRH ER family of sites (e.g., 新仁 UCC, HAH pages).

## Files in this folder

| File | Purpose |
|---|---|
| `theme.css` | Full reusable stylesheet — design tokens + all components |
| `logo-icon.svg` | **Icon-only** HRH mark (cropped from official logo, viewBox `0 0 118 93.933`) — use in navbars, favicons, compact headers |
| `logo-full.svg` | Official full logo (icon + hospital name text, `254.697 × 93.933`) — use in documents, footers, print |
| `template.html` | Blank starter page wired to `theme.css` with one example of every component |
| `DESIGN.md` | This document |

## 1. Color palette（色彩）

### Site palette
| Token | Hex | Usage |
|---|---|---|
| `--navy` | `#0d2c54` | Primary dark — topbar, footer, dark emphasis sections, headings |
| `--navy-2` | `#123a6d` | Gradient partner for navy |
| `--blue` | `#1a5fa8` | Primary action blue — links, kickers, card borders, timeline dots |
| `--blue-light` | `#3d85c6` | Secondary blue — gradients, bar fills, card bottom borders |
| `--sky` | `#e8f1f9` | Light tint — chips, hover states, icon backgrounds, table headers |
| `--sky-2` | `#d3e4f3` | Light line — timeline track, table borders |
| `--accent` | `#f0a830` | Gold — CTAs, highlight cards, KPI emphasis, section bars. **Use sparingly: gold = "the thing to look at"** |
| `--text` | `#22303f` | Body text |
| `--muted` | `#5b6b7c` | Secondary/caption text |

### Official logo colors (do not restyle the logo itself)
| Color | Hex | Where |
|---|---|---|
| Logo blue | `#1D2088` | Mark + swoosh |
| Logo red | `#E60012` | 仁 character accents + crossbar |
| Name blue | `#1A3F74` | Hospital name (full logo only) |
| Latin gray | `#7F7F7F` | Latin text (full logo only) |

Dark-section text colors: headings `#fff`, body `#d8e6f5`, captions `#9cc7ee` / `#a8c4e0` / `#c4d8ec`.

## 2. Typography（字體）

- **Family:** `'Noto Sans TC', "Microsoft JhengHei", sans-serif` (Google Fonts, weights 300/400/500/700/900)
- **Language:** Traditional Chinese, Taiwan (`<html lang="zh-Hant-TW">`)
- Headings: weight 900, navy; H1 `clamp(1.9rem,4.5vw,3rem)`, section H2 `clamp(1.5rem,3vw,2.1rem)`
- Kickers (English section labels): `.85rem`, weight 700, letter-spacing `.25em`, blue
- Body `1rem`/1.75 line-height; card body `.88–.92rem`; captions `.78–.85rem` muted

## 3. Shape, elevation & spacing

- Radius: `--radius: 14px` (cards), `999px` (pills/chips/buttons)
- Shadow: `--shadow: 0 6px 24px rgba(13,44,84,.10)` — one shadow token only
- Container: `.wrap` max-width **1140px**, `1.25rem` side padding
- Section rhythm: `4rem` vertical padding; backgrounds alternate `#f6f9fc` / `#fff` (`section:nth-of-type(even)`)
- Card hover: `translateY(-5/-6px)`, transition `.25s`

## 4. Components（元件一覽 — class names in `theme.css`）

| Component | Classes | Notes |
|---|---|---|
| Top info bar | `.topbar` | Navy strip, location + phone |
| Navbar | `nav.main`, `.logo`, `.navlinks` | **Single line, never wraps**; logo = `logo-icon.svg` at 58×46 + two-line text |
| Hero | `.hero`, `.tag`, `.lead`, `.cta`, `.hero-stats`, `.hstat` | Navy 120° gradient + 2 decorative circles |
| Buttons | `.btn-solid` (gold), `.btn-ghost` (white outline) | Pill-shaped |
| Section heading | `.sec-head` (`.kicker` + `h2` + `.bar` + `p`) | Centered; gold 56×4 bar under title |
| Formula equation | `.feq .pill`, `.formula`, `.fcard`, `.fcard.hl`, `.fop` | A = B + C + D layout; `.hl` = gold-top highlighted term |
| People cards | `.team-grid`, `.doc`, `.doc.part` | One row; `.part` = gray gradient for part-time staff |
| Callout note | `.team-note` | Sky bg, blue left border |
| Timeline | `.timeline`, `.tl-item`, `.tl-card`, `.kpi` | Numbered dots; KPI chips at card bottom |
| Dark policy section | `.sec-dark`, `.law-grid`, `.law-card`, `.law-table`, `.law-note`, `.law-now` | Glass cards on navy; gold badges; `.law-now` = gold strategy box |
| Feature cards | `.com-grid`, `.com-card` (`.ic`, `.flow`) | One row; blue bottom border → gold on hover; `.flow` = A → B → C line |
| Stat cards | `.data-grid`, `.dstat` | One row; blue left border (inline gold override for the headline stat) |
| Bar chart | `.bars`, `.brow`, `.brow.gold` | Pure CSS; width = percentage; gold = highlighted row |
| Light table | `.lab-table` (`.num`, `.gold`, `.tag2`) | Sky header row, hover rows, gold numbers for top values |
| Footer | `footer .cols`, `.fine` | Navy, 3 columns + fine print |

## 5. Layout rules（版面規則）

1. **Cards in one row** per section on desktop: grids use `grid-auto-flow:column; grid-auto-columns:1fr`. Breakpoints: ≤1000px → 2 columns; ≤640px → 1 column (navlinks hidden).
2. **Navbar in one line**: short link labels (2–4 characters), `white-space:nowrap`.
3. Dark navy section = the **one** emphasized section per page (in `index.html` it's the policy section, styled via `#law`; in `theme.css` it's generalized as `.sec-dark`).
4. Visual hierarchy: navy = structure, blue = interaction, gold = the single most important thing on screen.

## 6. Logo usage（標誌使用）

- **Navbar / compact:** `logo-icon.svg`, height 46px inside a 58×46 `.mark` box.
- **Documents / footer / print:** `logo-full.svg`.
- The icon was extracted from `https://www.hrh.com.tw/Templates/TEZ_C111093/images/all/logo.svg` (icon group occupies SVG x 0–118 of 254.697; text starts at x≈125).
- Never recolor the logo; the site palette is designed to harmonize with logo blue `#1D2088` and red `#E60012`.

## 7. Content conventions（內容慣例）

- All visitor-facing copy in Traditional Chinese (Taiwan); English only for kickers/labels.
- Emoji used as lightweight icons inside `.ic` / `.circ` containers (no icon font dependency).
- Demo disclaimer in footer: 本網站為示範用途.
