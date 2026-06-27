---
name: Neural Lab Directives
colors:
  surface: '#121317'
  surface-dim: '#121317'
  surface-bright: '#38393e'
  surface-container-lowest: '#0d0e12'
  surface-container-low: '#1a1b20'
  surface-container: '#1f1f24'
  surface-container-high: '#292a2e'
  surface-container-highest: '#343439'
  on-surface: '#e3e2e8'
  on-surface-variant: '#e7bdbb'
  inverse-surface: '#e3e2e8'
  inverse-on-surface: '#2f3035'
  outline: '#ad8886'
  outline-variant: '#5d3f3e'
  surface-tint: '#ffb3b1'
  primary: '#ffb3b1'
  on-primary: '#680011'
  primary-container: '#ff535a'
  on-primary-container: '#5b000d'
  inverse-primary: '#bf0027'
  secondary: '#d3fbff'
  on-secondary: '#00363a'
  secondary-container: '#00eefc'
  on-secondary-container: '#00686f'
  tertiary: '#c2c7c9'
  on-tertiary: '#2c3133'
  tertiary-container: '#8c9294'
  on-tertiary-container: '#252b2c'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffdad8'
  primary-fixed-dim: '#ffb3b1'
  on-primary-fixed: '#410007'
  on-primary-fixed-variant: '#92001c'
  secondary-fixed: '#7df4ff'
  secondary-fixed-dim: '#00dbe9'
  on-secondary-fixed: '#002022'
  on-secondary-fixed-variant: '#004f54'
  tertiary-fixed: '#dee3e5'
  tertiary-fixed-dim: '#c2c7c9'
  on-tertiary-fixed: '#171c1e'
  on-tertiary-fixed-variant: '#424849'
  background: '#121317'
  on-background: '#e3e2e8'
  surface-variant: '#343439'
typography:
  display-lg:
    fontFamily: Montserrat
    fontSize: 64px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  code-sm:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-caps:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.1em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 80px
  max-width: 1440px
---

## Brand & Style

This design system is engineered for an **AI Generative Programming Portfolio**, targeting technical recruiters, fellow engineers, and industry collaborators. The brand personality is **highly technical, innovative, and authoritative**, mirroring the precision of a digital laboratory.

The visual style blends **Modern Corporate** structure with **Glassmorphism** and **Sleek High-Tech** accents. It evokes an emotional response of "controlled power"—where complex generative processes are managed through a refined, user-centric interface. Key characteristics include high-contrast interactive elements, glowing indicators inspired by IDE status lights, and a rigorous adherence to structural hierarchy.

## Colors

The palette is anchored in a **true-dark environment** to reduce eye strain and maximize the impact of glowing accents.

*   **Primary (Tech Red):** A high-vibrancy red inspired by the chatbot avatar, used for critical actions, error states, and high-priority branding elements.
*   **Secondary (Electric Cyan):** A digital blue used for data visualizations, syntax highlighting, and secondary interactive states, providing a "cool" balance to the red.
*   **Tertiary/Neutrals:** Stark whites and cool grays for maximum legibility against deep black (#020202) backgrounds.
*   **Functional Gradients:** Subtle radial gradients (Surface Gray to Background Deep) should be used on large containers to provide a sense of physical depth.

## Typography

The typography system prioritizes technical clarity and high-impact hierarchy.

1.  **Headlines (Montserrat):** Used for impactful titles. The geometric structure conveys modernism and strength.
2.  **Body (Inter):** The workhorse for long-form content. Its neutral, systematic nature ensures readability within dense technical documentation.
3.  **Data & Code (JetBrains Mono):** Reserved for snippets, technical labels, and system status indicators. This font reinforces the "Programming" aspect of the portfolio.

Always use `label-caps` for section headers and small navigation items to evoke a cockpit or laboratory interface feel.

## Layout & Spacing

The design system utilizes a **12-column fluid grid** for desktop, transitioning to a **4-column grid** for mobile devices.

*   **Grid Philosophy:** Elements should align to a strict 8px baseline grid to maintain a "mathematically perfect" technical appearance.
*   **Density:** Content density should be medium-high in dashboard views but low (lots of whitespace) in case-study views to emphasize high-quality imagery.
*   **Breakpoints:** 
    *   Mobile: < 768px (16px margins)
    *   Tablet: 768px - 1024px (32px margins, 12 columns)
    *   Desktop: > 1024px (80px margins or centered max-width).

## Elevation & Depth

Visual hierarchy is established through a **Glassmorphic Stack** rather than traditional drop shadows.

*   **Layer 0 (Background):** Deep #020202, occasionally featuring a very faint grid pattern (1px lines every 40px at 5% opacity).
*   **Layer 1 (Cards):** Semi-transparent surfaces (Background Gray at 60%) with a `backdrop-filter: blur(12px)`. 
*   **Layer 2 (Accents):** Glowing border highlights. Use a 1px solid border with a linear gradient. In active states, the border should "glow" using a small-spread outer glow of the primary color (`box-shadow: 0 0 8px primary`).
*   **Interactive Depth:** On hover, cards should increase in opacity and slightly scale (1.02x) to simulate the element moving toward the user.

## Shapes

The shape language balances modern approachability with technical precision.

*   **Primary Containers:** Use `rounded-lg` (16px) for main portfolio cards and content sections.
*   **Interactive Elements:** Buttons and input fields use `rounded-md` (8px) to maintain a sharper, more professional feel.
*   **Status Indicators:** Small circular pips (full rounded) are used to indicate "Live" or "Processing" states, often accompanied by a subtle pulse animation.

## Components

### Buttons
*   **Primary:** Solid Tech Red with white text. On hover, add a 4px Electric Cyan outer glow.
*   **Ghost:** Transparent background with 1px white border. On hover, background becomes 10% white.

### Cards
*   Glassmorphic background, 1px gradient stroke (Top-left to Bottom-right).
*   Internal padding should be consistent at 24px for desktop.

### Code Snippets
*   Background: True Black (#000000).
*   Header: A thin top bar containing the file name (JetBrains Mono) and three window control dots (Red, Gray, Gray).

### Input Fields
*   Dark gray fill with a bottom-only border highlight in Electric Cyan when focused.
*   Labels must always use the `label-caps` typography style.

### Chips/Tags
*   Small, `rounded-md` containers with a 1px Electric Cyan border and 12px Mono text. Used for "Tech Stack" listings.