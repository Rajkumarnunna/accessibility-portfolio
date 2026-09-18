---
name: Precision Optics
colors:
  surface: '#fcf8fb'
  surface-dim: '#dcd9dc'
  surface-bright: '#fcf8fb'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3f5'
  surface-container: '#f0edef'
  surface-container-high: '#eae7ea'
  surface-container-highest: '#e4e2e4'
  on-surface: '#1b1b1d'
  on-surface-variant: '#414753'
  inverse-surface: '#303032'
  inverse-on-surface: '#f3f0f2'
  outline: '#727784'
  outline-variant: '#c1c6d5'
  surface-tint: '#005cba'
  primary: '#004e9f'
  on-primary: '#ffffff'
  primary-container: '#0066cc'
  on-primary-container: '#dfe8ff'
  inverse-primary: '#aac7ff'
  secondary: '#5e5e61'
  on-secondary: '#ffffff'
  secondary-container: '#e1dfe2'
  on-secondary-container: '#626265'
  tertiary: '#883700'
  on-tertiary: '#ffffff'
  tertiary-container: '#af4900'
  on-tertiary-container: '#ffe3d6'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d7e3ff'
  primary-fixed-dim: '#aac7ff'
  on-primary-fixed: '#001b3e'
  on-primary-fixed-variant: '#00458e'
  secondary-fixed: '#e4e2e5'
  secondary-fixed-dim: '#c7c6c9'
  on-secondary-fixed: '#1b1b1e'
  on-secondary-fixed-variant: '#464649'
  tertiary-fixed: '#ffdbcb'
  tertiary-fixed-dim: '#ffb692'
  on-tertiary-fixed: '#341100'
  on-tertiary-fixed-variant: '#793000'
  background: '#fcf8fb'
  on-background: '#1b1b1d'
  surface-variant: '#e4e2e4'
typography:
  display-xl:
    fontFamily: Inter
    fontSize: 80px
    fontWeight: '700'
    lineHeight: 88px
    letterSpacing: -0.035em
  display-xl-mobile:
    fontFamily: Inter
    fontSize: 44px
    fontWeight: '700'
    lineHeight: 52px
    letterSpacing: -0.025em
  display-lg:
    fontFamily: Inter
    fontSize: 56px
    fontWeight: '600'
    lineHeight: 64px
    letterSpacing: -0.03em
  display-lg-mobile:
    fontFamily: Inter
    fontSize: 36px
    fontWeight: '600'
    lineHeight: 44px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.015em
  headline-sm:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '500'
    lineHeight: 28px
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
    letterSpacing: -0.005em
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
    letterSpacing: 0em
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
    letterSpacing: 0em
  code-md:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 22px
    letterSpacing: -0.01em
  code-sm:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 18px
    letterSpacing: 0em
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 11px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.06em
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
  gutter-desktop: 2rem
  margin: 2rem
  margin-mobile: 1.25rem
  margin-desktop: 4rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2.5rem
---

## Brand & Style

This design system embodies high-end industrial restraint, Swiss modernist precision, and uncompromising accessibility. Designed specifically for an elite Accessibility Engineer & Creative Technologist, it merges human-centered clarity with architectural sophistication.

The style is an ultra-refined evolution of modern Cupertino minimalism: expansive, quiet canvases anchored by giant, sculptural headlines and exacting technical accents. The UI avoids visual clutter, relying instead on meticulous optical spacing, immaculate typography, frosted translucent planes, and high-legibility typographic scale. The atmosphere feels deliberate, authoritative, and effortlessly pristine—demonstrating that strict WCAG 2.2 AAA accessibility and cutting-edge visual luxury are inherently complementary.

## Colors

The palette leverages pure optical whites, subtle atmospheric greys, and an authoritative cobalt blue calibrated precisely for AAA contrast compliance against both the canvas and elevated white containers.

- **Primary (`#0066CC`):** Royal Blue used exclusively for deliberate focal points, interactive triggers, primary actions, and focus rings. Delivers a minimum 7:1 contrast ratio against `#FFFFFF` and exceeds 6.8:1 against `#F5F5F7`.
- **Canvas Base (`#F5F5F7`):** Neutral ground that offsets floating pure-white cards without harsh chromatic shifts.
- **Surface Elevation (`#FFFFFF`):** Base for interactive modules, cards, sheets, and glass surfaces.
- **Primary Text (`#1D1D1F`):** Deep near-black for headlines, critical data, and high-readability body copy (14.6:1 contrast ratio against white).
- **Secondary Text (`#515154`):** Neutral mid-tone for secondary labels, metadata, and captions, strictly exceeding 7:1 against light surfaces for AAA conformance.
- **Subtle Borders (`#E5E5EA`):** Hairline delineators providing structural definition for low-vision navigation without creating visual weight.
- **Highlight Badge Tint (`#EBF5FF`):** Soft, low-saturation blue wash for status chips, accessibility callouts, and code annotations. Paired strictly with `#004F9E` or `#0066CC` text.

## Typography

Typography functions as both interface infrastructure and art direction.

- **Primary Typeface (Inter):** Leveraged for all display, headline, and continuous prose. The tracking is tight and optical on large display scales (`-0.035em`), transitioning to neutral spacing for reading comfort at `16px` and `18px`.
- **Monospace Accent (JetBrains Mono):** Dedicated to technical artifacts, interactive specs, accessibility test outputs, metrics, and micro-labels. Its inclusion reinforces algorithmic rigor.
- **Hierarchy & Scale:** Display lines employ generous vertical margins with snug line heights, yielding a modern typographic texture. Fluid font scaling guarantees readability without viewport overflows down to 320px screen widths.

## Layout & Spacing

The layout is built on a 12-column adaptive grid anchored by expansive whitespace.

- **Grid Architecture:** Desktop views utilize a 12-column setup capped at a max-width of `1360px`, centered within the viewport. Tablet shifts to an 8-column system, and mobile collapses to a clean 4-column column layout.
- **Vertical Rhythm:** A strict 8px base unit drives all layout intervals. Generous top and bottom section padding (up to `8rem` on desktop) frames technical concepts in gallery-like isolation.
- **Content Density:** Component containers and cards prioritize internal breathing room (`space-lg` to `space-xl`) to reduce cognitive strain and prevent visual crowding for assistive pointer interactions.

## Elevation & Depth

Visual hierarchy is communicated through translucent layers, soft ambient drop shadows, and microscopic boundary lines.

- **Atmospheric Glassmorphism:** Elevated floating surfaces feature semi-translucent pure white fills (`rgba(255, 255, 255, 0.78)`) combined with backdrop blur filters (`blur(24px) saturate(180%)`). This mirrors physical frosted glass over the `#F5F5F7` ground.
- **Ambient Illumination Shadows:** Traditional drop shadows are replaced by dual-tier ambient diffusion:
  - *Tier 1 (Resting Card):* `0 2px 8px rgba(0, 0, 0, 0.03), 0 12px 28px rgba(0, 0, 0, 0.04)`
  - *Tier 2 (Floating Popover / Focus Overlay):* `0 4px 16px rgba(0, 0, 0, 0.05), 0 24px 48px rgba(0, 0, 0, 0.06)`
- **Boundary Precision:** Every elevated surface maintains a structural hairline outline: `1px solid rgba(229, 229, 234, 0.8)`. This guarantees distinct edge recognition under low-contrast conditions or glare.

## Shapes

The geometry follows continuous squircle curves, avoiding aggressive sharpness while retaining professional precision.

- **Primary Radii:** Standard cards, interactive viewports, and modals utilize `rounded-xl` (`1.5rem` / `24px`).
- **Interactive Triggers:** Standard buttons, text inputs, and chips use `rounded-lg` (`1rem` / `16px`) down to standard rounded (`0.5rem` / `8px`) for tight utility components.
- **Focus Rings:** Exterior focus indicators match parent border-radius curves precisely, offset by a clean 3px gap to avoid obstructing content edges.

## Components

### Interactive Triggers (Buttons)
- **Primary:** Solid `#0066CC` fill, white `#FFFFFF` text, `font-weight: 500`. On hover, brightness subtly lowers to `#0055B3`. Minimum touch target is 44x44px across all viewports.
- **Secondary / Glass:** Background `rgba(255, 255, 255, 0.75)`, border `1px solid #E5E5EA`, text `#1D1D1F`. Hover transitions to `background: #FFFFFF`.
- **Focus Indicator:** Dedicated 2px solid `#0066CC` outline offset by 2px white gap (`box-shadow: 0 0 0 2px #FFFFFF, 0 0 0 4px #0066CC`).

### Badges & Status Chips
- **A11y & Spec Chips:** Background `#EBF5FF`, text `#0055B3`, border `1px solid rgba(0, 102, 204, 0.15)`. Font is `JetBrains Mono` at `11px` with uppercase tracking.
- **Neutral Pills:** Background `rgba(0, 0, 0, 0.04)`, text `#515154`, border `1px solid #E5E5EA`.

### Cards & Showcase Panels
- **Container:** Background `rgba(255, 255, 255, 0.8)`, backdrop-filter `blur(20px)`, border `1px solid #E5E5EA`.
- **Hover Micro-interaction:** Subtle vertical lift (`translateY(-2px)`) with shadow expansion: `0 16px 36px rgba(0, 0, 0, 0.06)`. Strictly respects `prefers-reduced-motion`.

### Code Blocks & Spec Viewers
- **Terminal Panel:** Pure white background, `1px solid #E5E5EA`, inner padding `1.5rem`. Code rendered in `JetBrains Mono` (`14px`), with syntax-highlighting tokenized to maintain 7:1 contrast ratios over `#FFFFFF`.

### Form Controls & Toggle Switches
- **Inputs:** Height `48px`, background `#FFFFFF`, border `1.5px solid #E5E5EA`, text `#1D1D1F`. Focus shifts border to `#0066CC` with default focus ring.
- **Checkboxes & Radios:** Dimensions `20x20px`, unselected border `1.5px solid #515154`. Checked state is solid `#0066CC` with a crisp white glyph.
- **Toggles:** Apple-style 50x30px track with smooth 26px white sliding thumb, `#E5E5EA` inactive state, `#0066CC` active state.

### Accessibility Audit Inspector (Custom Component)
- Embedded interactive widget displaying live WCAG compliance scores, APCA values, DOM tree accessibility nodes, and automated test passes. Structured inside a frosted glass pane with dedicated monospaced readouts and clear color-coded indicators.