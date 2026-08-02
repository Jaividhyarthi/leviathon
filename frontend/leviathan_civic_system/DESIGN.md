---
name: Leviathan Civic System
colors:
  surface: '#fcf9f4'
  surface-dim: '#dcdad5'
  surface-bright: '#fcf9f4'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3ee'
  surface-container: '#f0ede9'
  surface-container-high: '#ebe8e3'
  surface-container-highest: '#e5e2dd'
  on-surface: '#1c1c19'
  on-surface-variant: '#424843'
  inverse-surface: '#31302d'
  inverse-on-surface: '#f3f0eb'
  outline: '#727972'
  outline-variant: '#c2c8c1'
  surface-tint: '#466551'
  primary: '#082717'
  on-primary: '#ffffff'
  primary-container: '#1f3d2b'
  on-primary-container: '#87a890'
  inverse-primary: '#accfb6'
  secondary: '#99461e'
  on-secondary: '#ffffff'
  secondary-container: '#fe9566'
  on-secondary-container: '#762c04'
  tertiary: '#1c2500'
  on-tertiary: '#ffffff'
  tertiary-container: '#2f3c06'
  on-tertiary-container: '#97a767'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#c8ebd1'
  primary-fixed-dim: '#accfb6'
  on-primary-fixed: '#022111'
  on-primary-fixed-variant: '#2f4d3a'
  secondary-fixed: '#ffdbcd'
  secondary-fixed-dim: '#ffb596'
  on-secondary-fixed: '#360f00'
  on-secondary-fixed-variant: '#7a3007'
  tertiary-fixed: '#d9eaa3'
  tertiary-fixed-dim: '#bdce89'
  on-tertiary-fixed: '#161f00'
  on-tertiary-fixed-variant: '#3e4c16'
  background: '#fcf9f4'
  on-background: '#1c1c19'
  surface-variant: '#e5e2dd'
typography:
  headline-xl:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 36px
  headline-md:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Public Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Public Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Public Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
  caption:
    fontFamily: Public Sans
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 16px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  container-margin-mobile: 20px
  container-margin-desktop: 64px
  gutter: 24px
  stack-sm: 12px
  stack-md: 24px
  stack-lg: 48px
---

## Brand & Style

The design system is anchored in the concepts of **Civic Trust, Credibility, and Editorial Clarity**. It serves as a bridge between the complexity of government bureaucracy and the lived experience of Indian citizens. The aesthetic avoids the typical "tech-startup" coldness in favor of a "Modern Institutional" approach—feeling as reliable as a passport and as accessible as a local newspaper.

The style is defined by **Minimalism and Editorial Structure**. It utilizes generous white space (specifically "Warm Cream" space) to reduce cognitive load when navigating high-stakes welfare data. Visual interest is generated through high-quality typography and a disciplined color palette rather than decorative flourishes. There is a total absence of gradients, blurs, or synthetic effects to maintain an atmosphere of grounded honesty.

## Colors

The palette is inspired by natural landscapes and traditional Indian architectural materials (forests, terracotta, stone), moving away from the "Government Blue" standard to foster a sense of organic accessibility.

- **Primary (Deep Forest Green):** Used for headers, primary actions, and brand identification. It conveys growth and official authority.
- **Secondary (Warm Terracotta):** Used sparingly as an accent for call-to-actions (CTAs) or to highlight specific benefits/eligibility status. 
- **Background (Cream):** The primary canvas. It reduces eye strain compared to pure white and feels more like high-quality paper or parchment.
- **Functional Colors:** Success states utilize a muted sage green (#8A9A5B), and error states use a muted rust (#A34732) to maintain the earthy, grounded tone of the design system.

## Typography

This design system uses a deliberate typographic contrast to establish hierarchy:

1.  **Playfair Display (Serif):** Used for headlines and section titles. It provides an authoritative, editorial feel that echoes traditional broadsheets and official documents.
2.  **Public Sans (Sans-Serif):** Used for all body copy, UI elements, and labels. It was chosen for its high legibility and "institutional" neutral tone, ensuring that complex information is easy to parse for all citizens.

**Styling Note:** Use `body-lg` for introductory paragraphs of a scheme. All labels should use `label-md` with slight letter-spacing to distinguish them from interactive text.

## Layout & Spacing

The layout philosophy follows a **Fixed Grid** approach for desktop and a **Fluid Column** approach for mobile. 

- **Desktop:** A 12-column grid with a max-width of 1200px. Content is centered.
- **Mobile:** A 4-column grid with 20px side margins.
- **Rhythm:** An 8px base unit drives all spacing. Vertical stacks of information should be generous (using `stack-md` or `stack-lg`) to allow the editorial typography room to breathe. 

In lists of schemes, use 24px gutters to ensure clear separation between cards.

## Elevation & Depth

This design system utilizes **Tonal Layering and Soft Ambient Shadows** to create depth without resorting to skeuomorphism or glassmorphism.

- **The Surface:** The primary background is the warm cream (#FAF7F2).
- **Cards:** Elevated cards use a pure white (#FFFFFF) background to pop against the cream base. 
- **Shadows:** Use a single, very soft "Realistic" shadow for cards: `0px 4px 20px rgba(31, 61, 43, 0.08)`. Note the use of the Primary Green color in the shadow's tint to maintain color harmony.
- **Interactive States:** Buttons do not use shadows; they rely on flat color shifts (filling or outlining) to denote state changes.

## Shapes

The shape language is "Softly Geometric." While the overall layout feels structured and grid-based, the corners of cards and buttons are rounded to feel approachable and modern.

- **Standard Cards:** 16px (`rounded-lg`) radius.
- **Buttons & Inputs:** 8px (`rounded-md`) radius.
- **Tags/Chips:** Fully rounded (pill-shaped) to distinguish them from buttons.
- **Icons:** 2px stroke width with slightly rounded caps/joins to match the typography.

## Components

### Buttons
- **Primary:** Solid Deep Forest Green (#1F3D2B) with white text. No shadow.
- **Secondary:** Outlined 2px Deep Forest Green with Green text.
- **Accent:** Solid Warm Terracotta (#C1653A) for critical "Apply Now" or "Check Eligibility" actions.

### Cards
- **Scheme Discovery Card:** 16px radius, white background, soft shadow. Features a `label-md` category tag at the top-left and the scheme name in `headline-md`.
- **Stat Card:** Background in a very light tint of the primary color, used for showing numbers (e.g., "Amount Disbursed").

### Input Fields
- **Style:** 2px border in Muted Grey (#6B6B6B). On focus, the border changes to Deep Forest Green. 
- **Labels:** Always placed above the field in `label-md` style.

### Feedback & Progress
- **Checklists:** Simple line-art checkboxes. When checked, the entire list item background shifts to a faint Sage Green tint.
- **Progress Bars:** Solid bars using a 2-color system: Deep Forest Green for the filled portion and a lighter tint for the track. No rounded ends on the inner bar.

### Imagery & Icons
- **Icons:** 24px grid, 2px stroke. No fills. Simple, literal metaphors only.
- **Photography:** Use "Editorial Documentarian" style photos. Focus on authentic Indian contexts—farmers in fields, students in local schools, or organized paperwork. Photos should have a warm, natural temperature to match the cream/tertiary colors.