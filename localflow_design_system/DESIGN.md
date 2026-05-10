---
name: LocalFlow Design System
colors:
  surface: '#121317'
  surface-dim: '#121317'
  surface-bright: '#38393d'
  surface-container-lowest: '#0d0e12'
  surface-container-low: '#1a1b1f'
  surface-container: '#1e1f23'
  surface-container-high: '#292a2e'
  surface-container-highest: '#343539'
  on-surface: '#e3e2e7'
  on-surface-variant: '#d3c5ae'
  inverse-surface: '#e3e2e7'
  inverse-on-surface: '#2f3034'
  outline: '#9b8f7a'
  outline-variant: '#4f4634'
  surface-tint: '#f6be39'
  primary: '#f6be39'
  on-primary: '#402d00'
  primary-container: '#d4a017'
  on-primary-container: '#503a00'
  inverse-primary: '#795900'
  secondary: '#c8c6c5'
  on-secondary: '#313030'
  secondary-container: '#474746'
  on-secondary-container: '#b7b5b4'
  tertiary: '#a9c7ff'
  on-tertiary: '#003062'
  tertiary-container: '#72a9ff'
  on-tertiary-container: '#003d7a'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffdfa0'
  primary-fixed-dim: '#f6be39'
  on-primary-fixed: '#261a00'
  on-primary-fixed-variant: '#5c4300'
  secondary-fixed: '#e5e2e1'
  secondary-fixed-dim: '#c8c6c5'
  on-secondary-fixed: '#1c1b1b'
  on-secondary-fixed-variant: '#474746'
  tertiary-fixed: '#d6e3ff'
  tertiary-fixed-dim: '#a9c7ff'
  on-tertiary-fixed: '#001b3d'
  on-tertiary-fixed-variant: '#00468b'
  background: '#121317'
  on-background: '#e3e2e7'
  surface-variant: '#343539'
typography:
  display:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
---

## Brand & Style

This design system is built on a foundation of **High-Contrast Minimalism**. It targets a professional audience that values efficiency, precision, and a premium feel. The aesthetic is "Technical Elegance"—stripping away unnecessary decoration to focus on clarity and high-quality execution.

The brand personality is defined by:
*   **Trustworthy:** Utilizing a structured grid and stable, neutral foundations.
*   **Efficient:** Prioritizing legibility and clear information hierarchy to reduce cognitive load.
*   **Premium:** Employing a sophisticated accent color and generous whitespace to create an atmosphere of exclusivity and focus.

The visual style utilizes deep blacks and subtle grays to create "infinite depth," allowing the burnt yellow accent to act as a precise functional tool for navigation and calls to action.

## Colors

The palette is designed for a high-contrast dark mode experience, ensuring that information pops against a deep background.

*   **Primary (Burnt Yellow):** `#D4A017`. Used exclusively for primary actions, active states, and critical highlights. It should be used sparingly to maintain its impact.
*   **Surface Hierarchy:**
    *   **Base:** `#000000` (Pure Black) for the main application background.
    *   **Surface:** `#121212` for cards and containers.
    *   **Elevated:** `#1C1C1E` for nested elements or floating menus.
*   **Neutrals:**
    *   **Text Primary:** `#FFFFFF` (90% opacity).
    *   **Text Secondary:** `#8E8E93`.
    *   **Borders:** `#2C2C2E`. These are kept subtle to maintain the minimalist aesthetic while providing necessary structure.

## Typography

This design system uses **Inter** exclusively to lean into its utilitarian and modern character. 

*   **Hierarchy:** Use `Display` and `Headline` styles for page titles and major section headers. `Label-sm` should be used for category headers or metadata, always in uppercase with increased letter-spacing.
*   **Weight:** Stick to Semibold (600) for headers and Medium (500) for interactive elements like buttons and navigation items. Regular (400) is reserved for body copy to ensure maximum readability against the dark background.
*   **Contrast:** Maintain high contrast between primary white text and secondary gray text to guide the eye through the information architecture.

## Layout & Spacing

The layout philosophy follows a **Fixed-Fluid Hybrid Grid**. Content is housed within a 12-column grid on desktop, maxing out at 1280px.

*   **Rhythm:** An 8px linear scale governs all padding and margins (8, 16, 24, 32, 48, 64).
*   **Grid Structure:** Use 24px gutters to allow the minimalist elements room to breathe. 
*   **Breakpoints:** 
    *   **Mobile (<768px):** 4 columns, 20px margins.
    *   **Tablet (768px - 1024px):** 8 columns, 32px margins.
    *   **Desktop (>1024px):** 12 columns, 64px margins.
*   **Alignment:** Elements should be strictly aligned to the grid to reinforce the "Trustworthy" brand personality.

## Elevation & Depth

This design system avoids heavy shadows in favor of **Tonal Layering** and **Subtle Outlines**.

*   **Surfaces:** Depth is communicated by shifting the background color slightly lighter as elements "rise" toward the user. Base is `#000000`, the first container level is `#121212`, and floating elements (like tooltips or dropdowns) are `#1C1C1E`.
*   **Outlines:** Every elevated surface must have a 1px solid border of `#2C2C2E`. This provides crisp definition without the "muddiness" of traditional shadows.
*   **Shadows:** When necessary (e.g., for modal windows), use a single, highly diffused shadow: `0px 12px 32px rgba(0, 0, 0, 0.5)`.

## Shapes

The shape language is **Soft-Geometric**. By using a subtle `0.25rem` (4px) base radius, the UI feels modern and engineered rather than "bubbly" or "friendly."

*   **Base (4px):** Standard buttons, input fields, and checkboxes.
*   **Large (8px):** Cards and main content containers.
*   **Extra Large (12px):** Modals and large decorative elements.
*   **Interaction:** Avoid pill-shaped buttons; stick to the Soft (4px) radius to maintain the professional, high-contrast architectural feel.

## Components

*   **Buttons:** 
    *   *Primary:* Burnt Yellow background with black text. No shadow.
    *   *Secondary:* Transparent background with a 1px border (`#2C2C2E`) and white text.
*   **Inputs:** Dark gray background (`#121212`) with a subtle border. Focus state is indicated by changing the border color to the primary burnt yellow.
*   **Cards:** Use the `#121212` surface color with a 1px border. No shadows should be applied to cards unless they are interactive and currently hovered.
*   **Chips:** Small, rectangular shapes with 4px radius. Use a light gray background (`#2C2C2E`) with white text for a high-contrast, technical look.
*   **Navigation:** Top or side navigation should be semi-transparent black with a backdrop-blur (20px) to provide a hint of the content underneath while maintaining readability.
*   **Lists:** Items separated by 1px dividers (`#1A1A1A`). Hover states should use a subtle background shift to `#1C1C1E`.