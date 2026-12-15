---
name: Fairley Solutions LLC
colors:
  surface: '#f9faf8'
  surface-dim: '#d9dad8'
  surface-bright: '#f9faf8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f4f2'
  surface-container: '#edeeec'
  surface-container-high: '#e7e8e6'
  surface-container-highest: '#e2e3e1'
  on-surface: '#191c1b'
  on-surface-variant: '#44474d'
  inverse-surface: '#2e3130'
  inverse-on-surface: '#f0f1ef'
  outline: '#75777e'
  outline-variant: '#c4c6ce'
  surface-tint: '#4d5f7d'
  primary: '#000615'
  on-primary: '#ffffff'
  primary-container: '#0b1f3a'
  on-primary-container: '#7587a7'
  inverse-primary: '#b5c7ea'
  secondary: '#795900'
  on-secondary: '#ffffff'
  secondary-container: '#ffc642'
  on-secondary-container: '#715300'
  tertiary: '#000614'
  on-tertiary: '#ffffff'
  tertiary-container: '#0c1f39'
  on-tertiary-container: '#7687a6'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d6e3ff'
  primary-fixed-dim: '#b5c7ea'
  on-primary-fixed: '#071c36'
  on-primary-fixed-variant: '#364764'
  secondary-fixed: '#ffdfa0'
  secondary-fixed-dim: '#f6be3a'
  on-secondary-fixed: '#261a00'
  on-secondary-fixed-variant: '#5c4300'
  tertiary-fixed: '#d5e3ff'
  tertiary-fixed-dim: '#b6c7e9'
  on-tertiary-fixed: '#081c35'
  on-tertiary-fixed-variant: '#364763'
  background: '#f9faf8'
  on-background: '#191c1b'
  surface-variant: '#e2e3e1'
typography:
  display-lg:
    fontFamily: DM Sans
    fontSize: 56px
    fontWeight: '700'
    lineHeight: 64px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: DM Sans
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 44px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: DM Sans
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: -0.015em
  headline-lg-mobile:
    fontFamily: DM Sans
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 36px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: DM Sans
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: DM Sans
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: DM Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: DM Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: DM Sans
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-lg:
    fontFamily: DM Sans
    fontSize: 15px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-md:
    fontFamily: DM Sans
    fontSize: 13px
    fontWeight: '500'
    lineHeight: 18px
    letterSpacing: 0.02em
  label-sm:
    fontFamily: DM Sans
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.04em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  gutter: 1.5rem
  gutter-mobile: 1rem
  margin: 5rem
  margin-tablet: 2.5rem
  margin-mobile: 1.25rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2.5rem
---

## Brand & Style

This design system supports Fairley Solutions LLC, a corporate finance, tax preparation, and accounting firm serving business owners, executives, and high-net-worth individuals. The interface must project authority, precision, and enduring trust while remaining approachable and clear during complex financial workflows.

The visual language blends **Corporate / Modern** structure with **High-Contrast / Bold** architectural sectioning:
- **Alternating Dark & Light Canvases:** Deep navy surfaces establish institutional gravitas for hero moments, key metrics, and footers, while off-white canvases provide crisp, high-legibility environments for detailed financial breakdowns and forms.
- **Architectural Section Transitions:** Large rounded top corners on alternating sections create a distinct, modern editorial cadence that softens rigid corporate grids without sacrificing professionalism.
- **Gold Accents:** Warm metallic gold gradients draw immediate attention to primary actions, active navigation states, and key financial highlights.

## Colors

The palette pairs authoritative deep navies with a warm gold accent and crisp neutral surfaces, alternating between light and dark section backgrounds.

### Light Sections
- **Section Background:** Off-white (`#F4F5F3`)
- **Card Surface:** Pure white (`#FFFFFF`)
- **Headings & Primary Text:** Deep navy (`#0B1F3A`)
- **Body Text:** Slate grey (`#5B6475`)

### Dark Sections
- **Primary Dark Background:** Deep navy (`#0B1F3A`)
- **Darker Section & Footer Background:** Darker navy (`#08162B`)
- **Card Surface:** Card navy (`#162842`)
- **Headings & Primary Text:** Pure white (`#FFFFFF`)
- **Body Text:** Muted cool grey (`#CBD2DC`) for legible contrast on dark surfaces.

### Accents & Highlights
- **Gold Gradient:** Linear gradient from `#E8B22E` to `#F7DC8A`, reserved for primary call-to-action buttons, active tab indicators, and key numeric or status highlights.
- **Text on Gold:** Deep navy (`#0B1F3A`) to ensure WCAG AA contrast on bright gold surfaces.

## Typography

**DM Sans** is used exclusively across all typographic roles in weights `400`, `500`, `600`, and `700`. Its geometric clarity and low-contrast strokes convey modern financial precision while remaining highly legible in dense tables, tax summaries, and form inputs.

- **Headlines & Display:** Use weights `600` and `700` with tight negative letter-spacing (`-0.01em` to `-0.02em`) to anchor section headers and hero statements.
- **Body Copy:** Use weight `400` at `16px`–`18px` with generous line height (`1.5x`) for effortless reading of advisory content.
- **Labels & Eyebrows:** Use weights `500` and `600` with slight positive tracking (`0.01em`–`0.04em`) for buttons, tabs, and uppercase section eyebrows.
- **Responsive Scaling:** Display and large headline levels step down to mobile-specific tokens (`display-lg-mobile`, `headline-lg-mobile`) below `768px` to preserve hierarchy without wrapping awkwardly.

## Layout & Spacing

This design system uses a **12-column fluid grid** with a maximum content container width of `1280px` centered within full-bleed alternating background sections.

- **Desktop (`>= 1024px`):** 12 columns, `24px` (`1.5rem`) gutters, and `80px` (`5rem`) outer margins.
- **Tablet (`768px – 1023px`):** 8 columns, `24px` (`1.5rem`) gutters, and `40px` (`2.5rem`) outer margins. Multi-column card grids reflow from 3–4 columns to 2 columns.
- **Mobile (`< 768px`):** 4 columns, `16px` (`1rem`) gutters, and `20px` (`1.25rem`) outer margins. All content stacks vertically into a single column.
- **Vertical Rhythm:** Alternating sections use generous top and bottom padding (`space-xl` multiplied as needed) so the large rounded top corners have breathing room above section headings.

## Elevation & Depth

Visual hierarchy relies primarily on **tonal layers** rather than heavy drop shadows, reinforcing a clean, institutional aesthetic:

- **Section-Level Contrast:** Alternating between `#F4F5F3` (light), `#0B1F3A` (deep navy), and `#08162B` (darker navy) establishes clear structural separation between page bands.
- **Card Layering:** On light sections, `#FFFFFF` cards sit cleanly over `#F4F5F3` backgrounds with a subtle `1px` low-contrast border (`rgba(11, 31, 58, 0.08)`). On dark sections, `#162842` cards lift subtly from `#0B1F3A` or `#08162B` backgrounds with a `1px` border (`rgba(255, 255, 255, 0.08)`).
- **Ambient Shadows:** Reserved strictly for floating overlays (dropdowns, modals, sticky navigation) using a soft, navy-tinted shadow (`0 12px 32px rgba(8, 22, 43, 0.14)`).

## Shapes

The design system pairs **rounded** component corners (`0.5rem` base, `1rem` for cards and containers) with **architectural rounded top corners** on full-bleed alternating sections:

- **Section Top Corners:** Full-width sections feature large rounded top-left and top-right corners (`80px` on desktop, `48px` on tablet, `32px` on mobile) to create a signature layered overlap effect as sections transition between light and dark backgrounds.
- **Components & Cards:** Cards use `16px` (`1rem`) border-radius, while buttons, inputs, and chips use `8px` (`0.5rem`) border-radius for a cohesive, approachable geometry.

## Components

- **Buttons:**
  - *Primary:* Gold linear gradient (`#E8B22E` to `#F7DC8A`) with `#0B1F3A` bold (`600`) text, `8px` border-radius, and `12px 24px` padding. Hover state slightly deepens the gold tone.
  - *Secondary (Light Surface):* Transparent fill with `1.5px` `#0B1F3A` border and `#0B1F3A` text.
  - *Secondary (Dark Surface):* Transparent fill with `1.5px` `#FFFFFF` border and `#FFFFFF` text.
- **Cards:**
  - *Light Section Cards:* `#FFFFFF` background, `16px` border-radius, `24px` (`space-lg`) internal padding, and `1px solid rgba(11, 31, 58, 0.08)`.
  - *Dark Section Cards:* `#162842` background, `16px` border-radius, `24px` (`space-lg`) internal padding, and `1px solid rgba(255, 255, 255, 0.08)`.
- **Tabs & Chips:**
  - Active tabs and selected filter chips use the gold gradient (`#E8B22E` to `#F7DC8A`) with `#0B1F3A` text. Inactive states use subtle tinted backgrounds (`rgba(11, 31, 58, 0.06)` on light, `rgba(255, 255, 255, 0.08)` on dark).
- **Input Fields:**
  - `8px` border-radius, `48px` height, `#FFFFFF` background on light sections (or `#162842` on dark sections) with a `1px` border. Focus state highlights with a `2px` `#E8B22E` ring.
- **Checkboxes & Radio Buttons:**
  - `20px` touch target, `4px` radius for checkboxes, full circle for radios. Checked states fill with `#0B1F3A` (light mode) or `#E8B22E` (dark mode).
- **Lists:**
  - Clean vertical stacks with `12px` (`space-sm` to `space-md`) item gaps, using gold (`#E8B22E`) checkmarks or bullet indicators for service and feature breakdowns.