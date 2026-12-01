---
name: Diseño Web II Academic Studio
colors:
  surface: '#f9f9f9'
  surface-dim: '#dadada'
  surface-bright: '#f9f9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f3'
  surface-container: '#eeeeee'
  surface-container-high: '#e8e8e8'
  surface-container-highest: '#e2e2e2'
  on-surface: '#1b1b1b'
  on-surface-variant: '#3a4a49'
  inverse-surface: '#303030'
  inverse-on-surface: '#f1f1f1'
  outline: '#6a7a7a'
  outline-variant: '#b9cac9'
  surface-tint: '#006a6a'
  primary: '#006a6a'
  on-primary: '#ffffff'
  primary-container: '#00ffff'
  on-primary-container: '#007272'
  inverse-primary: '#00dddd'
  secondary: '#626200'
  on-secondary: '#ffffff'
  secondary-container: '#e7e700'
  on-secondary-container: '#666600'
  tertiary: '#5a5f62'
  on-tertiary: '#ffffff'
  tertiary-container: '#e2e6ea'
  on-tertiary-container: '#62676a'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#00fbfb'
  primary-fixed-dim: '#00dddd'
  on-primary-fixed: '#002020'
  on-primary-fixed-variant: '#004f4f'
  secondary-fixed: '#eaea00'
  secondary-fixed-dim: '#cdcd00'
  on-secondary-fixed: '#1d1d00'
  on-secondary-fixed-variant: '#494900'
  tertiary-fixed: '#dfe3e7'
  tertiary-fixed-dim: '#c3c7cb'
  on-tertiary-fixed: '#171c1f'
  on-tertiary-fixed-variant: '#43474b'
  background: '#f9f9f9'
  on-background: '#1b1b1b'
  surface-variant: '#e2e2e2'
typography:
  headline-xl:
    fontFamily: Space Grotesk
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 38px
  headline-lg:
    fontFamily: Space Grotesk
    fontSize: 26px
    fontWeight: '700'
    lineHeight: 32px
  headline-md:
    fontFamily: Space Grotesk
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 26px
  headline-sm:
    fontFamily: Space Grotesk
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 24px
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  body-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
  label-lg:
    fontFamily: Space Grotesk
    fontSize: 14px
    fontWeight: '700'
    lineHeight: 18px
  label-md:
    fontFamily: Space Grotesk
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
  label-sm:
    fontFamily: Space Grotesk
    fontSize: 10px
    fontWeight: '700'
    lineHeight: 14px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  gutter: 1rem
  margin: 1rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2rem
---

## Brand & Style
The design system serves an academic syllabus, project tracker, and critique platform for students in 'Diseño Web II' (Web Design II). The visual personality merges editorial design education with an energetic **Neo-Brutalist & Risograph Sketch** aesthetic: tactile, irreverent, structured, and overtly creative. 

The mood strikes an intentional balance between rigorous digital design principles and loose, sketchbook-inspired doodles. Visuals leverage crisp, uniform black strokes (2px to 3px solid ink lines), stark white canvas surfaces, saturated screen-print spot highlights (electric cyan and bright yellow), and raw hard-edged drop shadows. The interface treats the mobile screen as an interactive studio sketchbook, instilling confidence, playfulness, and immediate clarity in design students navigating project briefs, grades, and code critiques.

## Colors
The palette is hyper-disciplined, referencing risograph print production and classic ink-on-paper drafts:

- **Primary (`#00FFFF` / Electric Cyan):** The primary focal accent. Applied to active states, selected tooltips, prominent primary buttons, and critical interactive nodes.
- **Secondary (`#FFFF00` / Bright Yellow):** The highlighter pencil tone. Dedicated to status badges, notifications, active lecture modules, and secondary callouts.
- **Ink Black (`#000000`):** The structural backbone. Used for all primary typography, icons, solid 2px–3px outlines, and hard 90° offset cast shadows.
- **Canvas White (`#FFFFFF`):** Base surface for cards, dialogs, and main sheet backdrops.
- **Tertiary & Muted Accents (`#F0F4F8` and `#F8F9FA`):** Soft blueprint/paper-tinted undertones used for background canvases, disabled modules, and secondary card containers to reduce high-contrast visual fatigue without sacrificing vibrancy.

## Typography
Typography is paired to bridge technical rigor with expressive editorial style:

- **Display & Headings (Space Grotesk):** Brings geometric, tech-forward, and idiosyncratic letterforms reminiscent of web engineering and early modular type experiments. Headlines are set tight with prominent weights (600/700) to anchor each view.
- **Body & Continuous Reading (Plus Jakarta Sans):** Offers balanced apertures, exceptional legibility at small sizes, and a warm geometry that ensures long assignment briefs, rubric checklists, and critique comments remain comfortable on mobile screens.
- **Labels & Badges (Space Grotesk):** Rendered in uppercase or bold weights to emulate rubber-stamp markings, technical blueprint tags, and editorial categorization badges.

## Layout & Spacing
The layout model is optimized strictly for mobile portrait viewports with an adaptive fluid 4-column structure. 

- **Grid & Margins:** Standard mobile canvas margin is fixed at `1rem` (16px) with an internal column gutter of `1rem` (16px). This maximizes reading width while preventing ink borders and offset drop shadows from clipping against viewport boundaries.
- **Rhythm & Cadence:** Vertical spacing enforces an 8pt modular scale: `space-xs` (4px) for tight badge padding and inline icon offsets, `space-sm` (8px) for related form items, `space-md` (16px) for card interiors and standard gaps, and `space-xl` (32px) to clearly separate thematic lesson modules.
- **Surface Construction:** Modular layout blocks mimic paper cards stacked on a drafting table. Visual layering respects safe areas (top notch/island and bottom home indicators) using thick bounding dividing rules rather than soft gradations.

## Elevation & Depth
Depth completely eschews soft, blurry Gaussian drop shadows. Instead, it relies on **Brutalist Hard-Offset Cast Shadows** and crisp line weights:

- **Base Line Weight:** Every interactive container, card, badge, and button features a solid `2px` or `3px` black border (`#000000`).
- **Standard Elevation (Resting Cards & Interactive Elements):** Supported by a hard offset shadow: `box-shadow: 3px 3px 0px #000000`.
- **Raised Elevation (Floating Bars, Modals, Action Sheets):** Uses an exaggerated offset: `box-shadow: 5px 5px 0px #000000`.
- **Pressed & Active State:** Translates down and right by `2px` or `3px` with the shadow collapsing to `box-shadow: 0px 0px 0px #000000`, providing a satisfying, tactile physical snap.
- **Background Layering:** A subtle background graph paper pattern (16px light gray grid lines at `#E2E8F0` over `#F8F9FA`) provides drafting context beneath elevated white surface containers.

## Shapes
The shape strategy balances rigid geometric brutalism with approachable hand-drawn softness:

- **Containers & Cards:** Utilize a calibrated radius of `8px` (`roundedness: 2`) combined with the `2.5px` solid black stroke, preventing corners from feeling painfully razor-sharp while retaining their graphic cardboard/sticker character.
- **Badges & Pills:** Interactive filters, progress status tags, and avatar pill indicators employ fully rounded pill shapes (`9999px`) to create an immediate morphological contrast against rectangular course cards and module blocks.
- **Doodle Embellishments:** Accent highlights and decorative underline vectors feature irregular, sketched strokes (hand-drawn starbursts, underline squiggles, and hand-circled grades) drawn with the same ink black aesthetic.

## Components

### Buttons
- **Primary Action:** Solid Electric Cyan (`#00FFFF`) fill, 2.5px black border, 8px corner radius, bold `Space Grotesk` text, with a `3px 3px 0px #000000` hard shadow. On press, transforms `translate(2px, 2px)` with shadow vanishing to `0px 0px 0px`.
- **Secondary Action:** Bright Yellow (`#FFFF00`) fill with matching border and hard shadow.
- **Tertiary / Outline Button:** White (`#FFFFFF`) or paper cream (`#F0F4F8`) background with solid black outline and black label.

### Cards & Module Containers
- Solid `#FFFFFF` fill framed with a 2.5px black border and `3px 3px 0px #000000` drop shadow. Header sections inside cards are divided by a horizontal 2px black line. Internal card badges float in the top-right corner.

### Chips & Badges
- Pill-shaped (`rounded-full`) with a 1.5px to 2px black border.
- **Status Variants:** Yellow (`#FFFF00`) for "In Progress" or "Due Soon", Cyan (`#00FFFF`) for "Reviewed", and soft gray (`#F0F4F8`) for "Draft". Text is uppercase `label-sm` in bold `Space Grotesk`.

### Lists & Assignment Trackers
- List items feature 2px border separation with clean hollow circular bullets or custom hand-drawn checkmarks (`✓`).
- Alternating or highlighted items receive an inner flash of Cyan or Yellow tinting.

### Checkboxes & Radio Buttons
- **Checkbox:** Square box with 2px solid black border, 4px corner radius. Checked state fills with `#00FFFF` and a bold black checkmark vector.
- **Radio Button:** Concentric circular doodle-style rings with a 2px black border; active state fills the inner circle with `#FFFF00` or `#00FFFF`.

### Input Fields
- Flat white (`#FFFFFF`) surface with a 2px solid black outline and a subtle `2px 2px 0px #000000` resting shadow. Focus state transitions the border to an electric highlight (Cyan fill background hint or Yellow outline ring) with text set in `Plus Jakarta Sans`.

### Feedback & Critique Doodles
- Floating sticky-note containers (`#FFFF00` with 2px borders, slightly rotated at `-1deg` or `+1.5deg`) used for professor critiques, code hints, and peer reviews.