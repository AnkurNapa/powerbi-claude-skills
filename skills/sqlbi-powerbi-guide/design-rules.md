# Power BI Dashboard Design Rules — Compiled from Top Designers

> Compiled 2026-04-14 from Reid Havens, Bas Daans, Kurt Buhler, Enterprise DNA, IBCS, Numerro, Data Goblins, EPC Group, Lukas Reese, BIBB, and others.

---

## 1. CANVAS AND LAYOUT GRID

### Canvas Size
| Purpose | Width | Height | Ratio |
|---------|-------|--------|-------|
| Standard desktop | 1280 | 720 | 16:9 |
| Enhanced desktop | 1664 | 936 | 16:9 |
| Full HD | 1920 | 1080 | 16:9 |
| Mobile portrait | Custom | Custom | 9:16 or 4:3 |

**Rule: Always design on 1280x720 first.** It is the default and what 90% of users see.

### 8-Point Grid System
All spacing must be multiples of **8px**.

| Spacing type | Value | Use case |
|-------------|-------|----------|
| Tight | 16px (2 units) | Between related elements within a group |
| Medium | 24px (3 units) | Between visual groups |
| Section gap | 32px (4 units) | Between major sections |
| Outer margin | 24px | All 4 edges of the canvas |

### BIBB Module Grid
- Module size: **88px x 88px**
- Gutter between modules: **8px** per side = **16px** total gap
- This fits inside Power BI's native 96px gridline (88 + 8 = 96)
- Hold **Shift + Arrow** to move elements in 16px increments

### Page Zones (1280x720, 24px outer margin)
```
|<-- 24px -->|<------------ 1232px usable ------------>|<-- 24px -->|
|            |                                          |            |
| 24px       | HEADER BAR: 1232 x 48-56px               | 24px       |
|            |                                          |            |
|            | KPI STRIP: 1232 x 90-110px                |            |
|            | (3-5 cards, 16px gaps between)            |            |
|            |                                          |            |
|            | CONTENT AREA: 1232 x ~480px               |            |
|            | (2x2 or 3x2 chart grid, 16px gaps)        |            |
|            |                                          |            |
| 24px       | FOOTER (optional): 1232 x 24-32px         | 24px       |
```

Usable width: 1280 - 48 = **1232px**
Usable height: 720 - 48 = **672px**

---

## 2. TYPOGRAPHY

### Font Choice
- **Primary:** Segoe UI (Power BI default, designed for UI legibility)
- **Alternatives:** DIN, Roboto, Open Sans, Lato (all tabular-friendly Google fonts)
- **Fallback:** Arial or Calibri
- **Rule:** Use exactly **1 font family**, **2 weights** (Regular + Semibold), **4 sizes**

### Font Size Scale (1.309 multiplier)
| Element | Size (px) | Size (pt) | Weight | Use |
|---------|-----------|-----------|--------|-----|
| KPI callout value | 36px | 27pt | Semibold | Primary metric number |
| Page/report title | 24-32px | 18-24pt | Semibold | Top of page header |
| Section header | 18-24px | 14-18pt | Semibold | Chart titles, group labels |
| Body / data labels | 14-16px | 10-12pt | Regular | Table text, data labels |
| Axis labels | 12px | 9pt | Regular | Chart axes, footnotes |
| Smallest readable | 9px | 7pt | Regular | Absolute minimum (avoid if possible) |

### Power BI Theme Text Classes
| Class | Controls | Recommended size |
|-------|----------|-----------------|
| `label` | Table/matrix values | 10-12pt |
| `title` | Axis titles, chart titles | 14-16pt |
| `callout` | Card data labels, KPI values | 18-27pt |
| `header` | Key influencer headers | 14-16pt |

### Typography Rules
- KPI values: largest on the page, always Semibold
- Chart titles: Semibold, left-aligned, no title case -- use sentence case
- Axis labels: Regular weight, muted color (not black)
- Never use more than 2 font weights on a single page
- Minimum readable size on desktop: 9px / 7pt
- Minimum readable size on mobile: 12pt
- For TV/large screen: increase all sizes by 25-50%

---

## 3. COLOR RULES

### Palette Structure
- **Maximum colors per dashboard:** 5-7 distinct colors
- **Recommended:** 1 primary accent + 1 secondary accent + neutrals
- **Never reuse a color for different meanings across pages**

### Power BI Theme 10-Color Palette Slots
| Slot | Purpose | Example (Light) | Example (Dark) |
|------|---------|-----------------|----------------|
| 1 - Primary 1 | Lead data color | `#4E7CFF` | `#4E7CFF` |
| 2 - Primary 2 | Second series | `#7033FF` | `#7033FF` |
| 3 - Primary 3 | Third series | `#F65164` | `#F65164` |
| 4 - Secondary 1 | Supporting | `#22C0FF` | `#22C0FF` |
| 5 - Secondary 2 | Supporting | `#DC7653` | `#DC7653` |
| 6 - Header | Title text | `#252423` | `#FFFFFF` |
| 7 - Text | Body text | `#717A90` | `#9CA3AF` |
| 8 - Slicer bg | Slicer fill | `#EEF1F7` | `#1E293B` |
| 9 - Visual bg | Card/chart fill | `#FFFFFF` | `#1E293B` |
| 10 - Page bg | Canvas fill | `#F6F8FC` | `#0F172A` |

### Color Palette Types by Data Type
| Data type | Palette | Rule |
|-----------|---------|------|
| Continuous (e.g. revenue over range) | Sequential | Single hue, light to dark |
| Above/below baseline | Diverging | Two hues + neutral midpoint |
| Categories (nominal) | Categorical | Distinct hues, similar saturation |

### Accessibility
- **Minimum text contrast ratio:** 4.5:1 (WCAG AA)
- Never use red/green as sole differentiator (color blindness)
- Pair color with directional symbols (arrows, triangles)
- Use blue/orange instead of red/green for better accessibility

### Semantic Colors
- **Positive / Good:** Green (or blue for accessibility)
- **Negative / Bad:** Red (or orange for accessibility)
- **Neutral / Baseline:** Gray
- **Highlight / Call to action:** Accent color (1 only)

---

## 4. DARK THEME DESIGN

### Tested Dark Mode Color Presets

| Preset | Canvas | Card Surface | Accent | Notes |
|--------|--------|-------------|--------|-------|
| **Charcoal** | `#18181B` | `#3F3F46` | `#F59E0B` | Best all-rounder |
| **Navy** | `#0F172A` | `#1E293B` | `#38BDF8` | Professional, corporate |
| **Midnight** | `#020617` | `#0F172A` | `#818CF8` | Deep, dramatic |
| **Dark Teal** | `#042F2E` | `#0D3D3B` | `#34D399` | Nature/sustainability |
| **Warm Stone** | `#1C1917` | `#292524` | `#F59E0B` | Warm-toned dashboards |
| **Warm Cocoa** | `#1A0F0A` | `#2D1B11` | `#D97706` | Warm, rich |

### Dark Mode Text Colors
- **Primary text (headings, values):** `#FFFFFF`
- **Secondary text (labels, muted):** `#9CA3AF`
- **Filter item font:** `#CCCCCC`

### Dark Mode Rules
1. **Never use pure black** `#000000` as background -- use dark gray/navy instead
2. Card surface must be **5-10% lighter** than canvas background
3. Reduce accent color saturation by **15-25%** vs. light mode equivalents
4. Limit accent colors to **1 primary + 1 secondary maximum**
5. Corner radius: **10-14px** (consistent across all cards)
6. Drop shadows are more important in dark mode for perceived elevation
7. Test contrast immediately when picking colors -- do not defer to end

### Dark Mode Spacing
- Outer margins: **24px**
- Gap between elements: **16px**
- Inner card padding: **8px**
- Header zone height: **48-56px**
- KPI card height: **90-110px**

---

## 5. KPI CARD DESIGN

### Dimensions
- **Height:** 90-110px
- **Width:** Divide available width by number of cards minus gaps
  - 3 cards in 1232px: each ~395px wide (with 16px gaps)
  - 4 cards in 1232px: each ~293px wide
  - 5 cards in 1232px: each ~232px wide
- **Card padding:** 12px (Power BI default post-Nov 2025)
  - Reduce to 8px if content feels cramped

### What to Show in Each KPI Card
1. **Primary value** -- largest element, Semibold, 18-27pt
2. **Label/title** -- concise, e.g. "Revenue MTD" not "Month-to-Date Revenue Value (USD, excl. returns)"
3. **Target or comparison** -- smaller, below primary value
4. **Variance (gap)** -- absolute AND percentage, with directional arrow
5. **Sparkline/trend** (optional) -- small trend line for context

### KPI Card Formatting Rules
- Apply conditional color to the **gap/variance only**, not the primary value
- Pair color with **directional symbols** (never color alone)
- Use blue/orange over red/green for accessibility
- Round aggressively: "518M" beats "517,893,412"
- Consistent decimal places and units across all KPIs
- Maximum **5 KPIs per page** (cognitive load limit)
- Place KPIs in **top-left area** of dashboard (F-pattern reading)
- Consistent sizing across all cards on the same row
- Show gap in both absolute and percentage terms

---

## 6. CHART DESIGN RULES

### Chart Selection Matrix
| Question | Use | Avoid |
|----------|-----|-------|
| Change over time? | Line chart | Pie chart, bar chart |
| Category comparison? | Horizontal bar chart | Pie with 8+ slices |
| Part-to-whole (2-5 items)? | Stacked bar or donut | 3D pie |
| Two-variable correlation? | Scatter plot | Dual-axis line chart |
| Single KPI value? | Card / gauge | Full chart for one number |
| Geographic distribution? | Filled / shape map | Overlapping bubble map |
| Detailed breakdown? | Matrix with conditional formatting | Flat table without hierarchy |

### Axis Formatting
- **Remove chart borders** (turn off visual border)
- **Turn off gridlines** unless they genuinely aid reading (most cases: off)
- If gridlines are needed: use very light gray, dashed, thin (0.5-1px)
- **Y-axis:** Show value axis with abbreviated units (K, M, B)
- **X-axis:** Show category axis, rotate labels only if absolutely necessary
- Set axis **display units** explicitly (don't let Power BI auto-decide)
- Set **decimal places** explicitly (usually 0 or 1)
- Axis label color: muted gray, not black (e.g. `#717A90` light / `#9CA3AF` dark)

### Data Labels
- Show data labels only when the chart has **few data points** (under 8-10)
- For bar charts: place labels **outside end** of bar
- For line charts: label only the **last point** or use a legend
- Never show data labels AND gridlines together -- pick one
- Match label font size to axis labels (9-12pt)

### General Chart Formatting
- Remove all chart titles that duplicate the section header above
- Left-align chart titles (sentence case)
- Remove legends when there is only 1 data series
- Position legends at top-left or top, never right (wastes chart space)
- Sort bar charts by value (descending), not alphabetically
- Start Y-axis at zero for bar/column charts (never truncate)
- Line charts may start at non-zero if clearly labeled
- Max visuals per page: **8-12** (over 15 causes performance issues)
- Target individual visual render: **< 500ms**

---

## 7. HEADER / TITLE BAR DESIGN

### Dimensions
- **Height:** 40-56px
- **Width:** Full usable width (1232px with 24px margins on 1280 canvas)

### Contents
- Company logo (small, do not oversized -- roughly 40x40px icon)
- Report title (left-aligned, 18-24pt Semibold)
- Optional: Last refresh date (right-aligned, small, muted color)
- Optional: Navigation buttons (40x40px icons, 40px spacing between)

### Formatting
- Background: solid rectangle, slightly different shade from canvas
  - Light mode: `#252423` (dark) or `#F6F8FC` (match canvas)
  - Dark mode: same as card surface color or 1 shade darker
- Text color: contrasting (white on dark header, dark on light header)
- Slim is better -- a **40-50px** header bar is ideal
- Do not use large logos or decorative images (increases file size, adds no value)

---

## 8. IBCS (International Business Communication Standards)

### Scenario Notation
| Scenario | Fill | Color/Pattern |
|----------|------|---------------|
| Actual (AC) | Solid fill | Dark: `#808080` (gray-black) |
| Previous Year (PY) | Solid fill | Lighter: `#BFBFBF` (medium gray) |
| Plan / Budget (PL/BU) | Outlined (white fill, border) | Outlined columns/bars |
| Forecast (FC) | Hatched fill pattern | `#AA8C00` (olive) for highlight |

### Variance Colors
| Meaning | Color | Hex |
|---------|-------|-----|
| Positive variance (good) | Green | `#8CB400` |
| Negative variance (bad) | Red | `#FF0000` |
| Actual highlight | Blue | `#0064FF` |
| PY highlight | Light blue | `#66A4FF` |
| Plan highlight | Pink/purple | `#FF008C` |

### IBCS Rules Summary
1. Use red and green **only for variances** -- never for data series
2. Solid fill = Actual, Outlined = Plan, Hatched = Forecast (always)
3. Lines for **time series**, bars/columns for **structural comparisons**
4. Avoid pie charts, radar charts, and sparklines in formal IBCS reports
5. Maintain **consistent scaling** across all charts (no manipulated axes)
6. Apply unified title concept: same position, same style, every chart
7. Design for **high information density** -- more data per page is better in IBCS
8. Charts must **prove the message** without verbal explanation
9. Colors serve communication only -- never decoration

---

## 9. COMMON MISTAKES (What NOT to Do)

### Layout Mistakes
1. Inconsistent alignment and spacing between visuals
2. No outer margins (visuals touching canvas edge)
3. More than 12-15 visuals on a single page
4. No visual hierarchy -- everything same size and weight
5. Horizontal scrolling on mobile

### Color Mistakes
1. More than 5-7 colors in a single dashboard
2. Using color as the sole indicator of meaning (accessibility failure)
3. Reusing a color for different meanings on different pages
4. Pure black background in dark mode
5. Highly saturated colors on dark backgrounds (causes eye strain)

### Typography Mistakes
1. Multiple font families on one page
2. Default 10pt for everything (no hierarchy)
3. Title case for chart titles (use sentence case)
4. Tiny axis labels that require squinting

### Chart Mistakes
1. 3D charts of any kind
2. Pie charts with more than 5 slices
3. Dual-axis charts (confusing, misleading)
4. Y-axis not starting at zero for bar/column charts
5. Gridlines AND data labels together (redundant)
6. Alphabetical sort on bar charts (sort by value instead)
7. Legends on the right side (wastes horizontal chart space)
8. Decorative images or large logos

### Performance Mistakes
1. Over 8 visuals causes page loads > 5 seconds
2. Background images over 2MB
3. Background image opacity over 15% (distracting)
4. Bidirectional relationships without justification

### Data Mistakes
1. Abbreviations in labels (hurts Copilot/AI compatibility)
2. No date table (relying on auto-generated hidden tables)
3. Missing alt text on visuals (accessibility failure)
4. No clear business context on KPIs (what is "good"?)

---

## 10. QUICK-REFERENCE CHEAT SHEET

```
CANVAS:          1280 x 720px (16:9)
OUTER MARGIN:    24px all sides
GAP BETWEEN:     16px (tight) / 24px (medium) / 32px (section)
GRID UNIT:       8px (all spacing = multiples of 8)

HEADER BAR:      1232 x 48px
KPI STRIP:       1232 x 100px (3-5 cards)
CONTENT AREA:    1232 x ~480px

FONT:            Segoe UI (Regular + Semibold only)
KPI VALUE:       27pt Semibold
TITLE:           18pt Semibold
CHART TITLE:     14pt Semibold
BODY TEXT:        11pt Regular
AXIS LABELS:      9pt Regular

MAX COLORS:       5-7 total
ACCENT COLORS:    1 primary + 1 secondary
CONTRAST:         4.5:1 minimum (WCAG AA)

DARK BG:          #18181B (charcoal) or #0F172A (navy)
DARK CARD:        #3F3F46 or #1E293B
DARK TEXT:        #FFFFFF (primary) / #9CA3AF (muted)
DARK ACCENT:      #F59E0B or #38BDF8

LIGHT BG:         #F6F8FC
LIGHT CARD:       #FFFFFF
LIGHT TEXT:       #252423 (primary) / #717A90 (muted)

MAX VISUALS/PAGE: 8-12
MAX KPIs/PAGE:    5
CORNER RADIUS:    10-14px
CARD PADDING:     8-12px
```

---

## Sources
- [Power BI Dark Mode Templates (Lukas Reese)](https://lukasreese.com/2025/12/18/power-bi-dark-mode-templates/)
- [Power BI Dashboard Design Best Practices (Lukas Reese)](https://lukasreese.com/2025/08/20/power-bi-dashboard-design-best-practices-guide/)
- [Dashboard Design for Power BI (Lukas Reese)](https://lukasreese.com/2025/12/20/dashboard-design-tool/)
- [Grid System in Power BI (BIBB)](https://bibb.pro/post/grid-system-applied-to-report-design-in-power-bi/)
- [20 Pixel Perfect Layout Guides (Not Just a Pretty Dashboard)](https://www.notjustaprettydashboard.com/20-pixel-perfect-power-bi-page-layout-guides/)
- [Power BI Dashboard Design System (PowerBIGraphs)](https://powerbigraphs.com/power-bi-dashboard-design-system/)
- [Power BI Themes Guide (Numerro)](https://www.numerro.io/guides/power-bi-themes)
- [Margins & Padding (Numerro)](https://www.numerro.io/data-visualization-design-tips/margins-padding)
- [IBCS Color Theme (dataviz.boutique)](https://dataviz.boutique/2017/03/07/get-powerbi-ibcs-color-theme-for-free/)
- [IBCS Top and Bottom 5 Rules](https://www.ibcs.com/resource/top-and-bottom-5-of-international-business-communication-standards/)
- [IBCS SUCCESS Formula (Medium)](https://medium.com/microsoft-power-bi/introduction-to-ibcs-understanding-the-ibcs-success-formula-222896db2a98)
- [IBCS Standards in Power BI (DeepWiki)](https://deepwiki.com/lukasreese/powerbi-claude-skills/2.5.1-ibcs-standards-and-approaches)
- [BI Style Guide (Analytics8)](https://www.analytics8.com/blog/what-your-bi-style-guide-should-include/)
- [KPI Card Best Practices (Tabular Editor)](https://tabulareditor.com/blog/kpi-card-best-practices-dashboard-design)
- [KPIs and Cards (Data Goblins)](https://data-goblins.com/power-bi/kpi-templates)
- [Enterprise Guide 2026 (EPC Group)](https://www.epcgroup.net/power-bi-dashboard-design-best-practices)
- [Typography in Power BI (DataRocks NZ)](https://buttondown.com/datarocksnz/archive/design-matters-9-what-the-font-in-practice/)
- [Dashboard Layout Design (Enterprise DNA)](https://blog.enterprisedna.co/dashboard-layout-design/)
- [Kurt Buhler PBIR-CLI (X/Twitter)](https://x.com/kurtbuhler/status/2037424951376949700)
- [Designing Dashboards in Dark Mode (Numerro)](https://www.numerro.io/blog/designing-dashboard-in-dark-mode)
- [Simply Modern Dark Theme (Metricalist)](https://metricalist.com/powerbi-solutions/simply-modern-dark/)
- [Zebra BI IBCS](https://zebrabi.com/ibcs/)
