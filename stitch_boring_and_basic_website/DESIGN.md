---
name: Clinical Minimalist
colors:
  surface: '#f9f9fa'
  surface-dim: '#dadadb'
  surface-bright: '#f9f9fa'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f4'
  surface-container: '#eeeeef'
  surface-container-high: '#e8e8e9'
  surface-container-highest: '#e2e2e3'
  on-surface: '#1a1c1d'
  on-surface-variant: '#4c4546'
  inverse-surface: '#2f3132'
  inverse-on-surface: '#f0f1f2'
  outline: '#7e7576'
  outline-variant: '#cfc4c5'
  surface-tint: '#5e5e5e'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#1b1b1b'
  on-primary-container: '#848484'
  inverse-primary: '#c6c6c6'
  secondary: '#5e5e5e'
  on-secondary: '#ffffff'
  secondary-container: '#e3e2e2'
  on-secondary-container: '#646464'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#1b1b1b'
  on-tertiary-container: '#848484'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e2e2e2'
  primary-fixed-dim: '#c6c6c6'
  on-primary-fixed: '#1b1b1b'
  on-primary-fixed-variant: '#474747'
  secondary-fixed: '#e3e2e2'
  secondary-fixed-dim: '#c7c6c6'
  on-secondary-fixed: '#1b1c1c'
  on-secondary-fixed-variant: '#464747'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c6'
  on-tertiary-fixed: '#1b1b1b'
  on-tertiary-fixed-variant: '#474747'
  background: '#f9f9fa'
  on-background: '#1a1c1d'
  surface-variant: '#e2e2e3'
typography:
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '500'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '500'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '500'
    lineHeight: 24px
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  body-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 16px
  label-lg:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.05em
  label-md:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Inter
    fontSize: 10px
    fontWeight: '600'
    lineHeight: 12px
    letterSpacing: 0.05em
spacing:
  gutter: 1.5rem
  margin: 2rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 2rem
  space-xl: 4rem
---

## Brand & Style

This design system embodies a stark, clinical, and uncompromisingly scientific aesthetic. The brand personality is clinical, trustworthy, transparent, and authoritative—stripping away decorative noise to focus entirely on efficacy and formulation truth. 

The aesthetic is strictly rooted in **Minimalism**, characterized by extreme whitespace, a restrained monochrome palette, razor-sharp alignment, and high-end pharmaceutical typography. The interface should evoke the feeling of a modern dermatological laboratory or a compounding pharmacy: precise, sterile, highly organized, and instilling absolute confidence through rigorous clarity.

## Colors

The color palette is strictly restrained to an absolute black-and-white foundation, punctuated only by subtle utilitarian grays. Pure black (`#000000`) provides absolute legibility and structure, while crisp, clinical off-whites (`#F4F4F5`) establish a sterile canvas. Mid-tone grays are reserved exclusively for secondary data, inactive states, and structural divider lines. Color is deployed only when mathematically necessary to convey functional states (such as active indicators or validation warnings), preserving the uncompromisingly austere atmosphere.

## Typography

Typography functions as precise data instrumentation. Built entirely on a utilitarian sans-serif foundation, the hierarchy relies on strict weight contrasts and tight tracking on micro-labels to mimic pharmaceutical packaging and clinical lab reports. All headings must be set in medium weight with disciplined negative letter-spacing, while technical specifications, ingredient percentages, and metadata utilize uppercase tracked-out labels for maximum legibility and authority.

## Layout & Spacing

This design system uses a strict fluid grid framework governed by mathematical proportions and generous negative space. The layout relies on precise alignment to vertical and horizontal axes, creating a sense of scientific order and exhaustive organization. 

Margins scale proportionally across viewpoints, ensuring that content blocks remain centered within expansive fields of whitespace. Component gaps are tightly controlled using a predictable exponential scale to maintain clear visual grouping without cluttering the interface.

## Elevation & Depth

Depth is conveyed exclusively through low-contrast outlines and meticulous structural boundaries rather than decorative drop shadows. Surfaces sit flat against the canvas, separated by hairline borders of neutral dark gray. This approach reinforces the clinical transparency and unpretentious nature of the interface, ensuring that information hierarchy is communicated purely through spatial organization, scale, and line weight.

## Shapes

All UI elements adhere to a strict zero-radius geometry (`0` roundedness). Sharp 90-degree corners reinforce the precision of medical instruments, laboratory slides, and pharmaceutical labels. Avoid any border-radius styling on containers, inputs, buttons, and image wrappers to preserve the uncompromising, industrial-clinical aesthetic.

## Components

Components are stripped down to their most functional expressions, reflecting the utilitarian nature of clinical equipment:

- **Buttons:** Rendered as solid black blocks with high-contrast white text for primary actions, and sharp 1px borders with transparent backgrounds for secondary actions. No hover scaling or rounded corners.
- **Chips:** Small, uppercase metadata tags encased in 1px hairline borders, used for ingredient callouts and concentration percentages (e.g., "NIACINAMIDE 10%").
- **Lists:** Structured data lists separated by precise horizontal hairline dividers, optimized for scan-ability of clinical trial results and ingredient lists.
- **Checkboxes & Radio Buttons:** Perfect squares and crisp concentric circles with high-contrast active states, entirely devoid of soft glows or checkmark flourishes.
- **Input Fields:** Flat, border-defined containers with monospaced or clean sans-serif text, featuring top-aligned structural labels for maximum data entry clarity.
- **Cards:** Content containers defined by crisp 1px borders and generous internal padding, holding modular product specs or scientific breakdowns without overlapping shadows.
- **Data Tables:** Dense, highly structured grids optimized for comparative formulation analysis, utilizing alternating row contrasts and strict column alignments.