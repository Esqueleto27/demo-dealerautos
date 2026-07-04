---
name: Andean Zenith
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
  on-surface-variant: '#c4c7c7'
  inverse-surface: '#e3e2e7'
  inverse-on-surface: '#2f3034'
  outline: '#8e9192'
  outline-variant: '#444748'
  surface-tint: '#c9c6c5'
  primary: '#c9c6c5'
  on-primary: '#313030'
  primary-container: '#0b0b0b'
  on-primary-container: '#7b7979'
  inverse-primary: '#5f5e5e'
  secondary: '#c8c6c5'
  on-secondary: '#313030'
  secondary-container: '#474746'
  on-secondary-container: '#b7b5b4'
  tertiary: '#e3c281'
  on-tertiary: '#402d00'
  tertiary-container: '#110a00'
  on-tertiary-container: '#91763c'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e5e2e1'
  primary-fixed-dim: '#c9c6c5'
  on-primary-fixed: '#1c1b1b'
  on-primary-fixed-variant: '#474646'
  secondary-fixed: '#e5e2e1'
  secondary-fixed-dim: '#c8c6c5'
  on-secondary-fixed: '#1b1b1b'
  on-secondary-fixed-variant: '#474746'
  tertiary-fixed: '#ffdf9f'
  tertiary-fixed-dim: '#e3c281'
  on-tertiary-fixed: '#261a00'
  on-tertiary-fixed-variant: '#5a430e'
  background: '#121317'
  on-background: '#e3e2e7'
  surface-variant: '#343539'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 64px
    fontWeight: '700'
    lineHeight: 72px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  body-lg:
    fontFamily: Manrope
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Manrope
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-caps:
    fontFamily: Manrope
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.1em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  container-max: 1440px
  gutter: 24px
  margin-desktop: 80px
  margin-mobile: 20px
  stack-lg: 64px
  stack-md: 32px
  stack-sm: 16px
---

## Brand & Style

The design system is engineered to evoke exclusivity, precision, and the quiet confidence of high-end automotive engineering. Targeting a high-net-worth demographic in Quito, the aesthetic balances the rugged majesty of the Andes with the sleek, polished surfaces of luxury vehicles.

The style is a sophisticated hybrid of **Minimalism** and **Glassmorphism**. It utilizes expansive negative space to allow product photography to breathe, while employing translucent, frosted layers to create a sense of depth and atmospheric perspective. The emotional response is one of "Sophisticated Silence"—where every element feels intentional, high-quality, and premium.

## Colors

This design system utilizes a "Void and Gold" palette to emphasize luxury.
- **Primary (#0B0B0B):** The deep black base, used for main backgrounds to create an infinite depth.
- **Secondary (#1C1C1C):** Charcoal, used for surface containers, cards, and elevated sections to differentiate from the background.
- **Tertiary (#C8A96A):** A muted, metallic Gold. Used sparingly for calls to action, active states, and critical highlights.
- **Neutral (#8E8E93):** A mid-tone gray for secondary text and borders to maintain low-contrast elegance.

The color mode is strictly **Dark**, ensuring that the metallic accents and vehicle silhouettes remain the focal point.

## Typography

Typography is used as a structural element. **Playfair Display** provides a classic, editorial feel for large headlines, echoing the heritage of luxury brands. **Manrope** is used for all functional text, providing a clean, modern contrast that ensures technical specifications are highly legible.

Large display type should favor tight letter spacing, while small labels should be tracked out for a technical, high-end feel.

## Layout & Spacing

The layout follows a **Fixed Grid** philosophy on desktop to maintain a controlled, cinematic composition. A 12-column grid is used with generous 80px side margins to push the content into a central focus area.

Vertical spacing is intentionally "breathable," using large `stack-lg` gaps between sections to prevent the UI from feeling cluttered. On mobile, the grid collapses to 4 columns, and margins reduce to 20px, but vertical rhythm remains spacious to maintain the premium feel.

## Elevation & Depth

Depth is communicated through **Glassmorphism** and subtle tonal layering rather than heavy shadows.
- **Surface 0:** The primary black background (#0B0B0B).
- **Surface 1:** Charcoal (#1C1C1C) containers with a 1px low-opacity border (White at 10% opacity).
- **Surface 2 (Floating):** Semi-transparent layers with a 20px backdrop-blur. Used for sticky navigation and modal overlays.
- **Highlights:** A soft, diffused Gold glow (opacity 15%) may be used behind featured vehicle imagery to create a halo effect.

## Shapes

The shape language is "Soft-Precision." We use subtle rounding (0.25rem to 0.75rem) to avoid the harshness of pure sharp corners while maintaining a professional, architectural structure. Buttons and secondary cards use the base `roundedness`, while main image containers use `rounded-lg`. Avoid pill-shapes as they appear too casual for this brand narrative.

## Components

### Vehicle Cards
Cards feature a charcoal background with a 1px interior border. The vehicle image should bleed to the top edges. Typography within the card is strictly aligned to a 16px internal padding.

### Navigation
The navigation bar is a "sticky" glass element. It uses a 70% opacity version of the primary color with a heavy backdrop-blur (30px) and a thin gold bottom-border (2px) that only appears on scroll.

### Filter Chips
Chips are outlined in neutral-gray with no fill. When active, they transition to a solid Gold (#C8A96A) fill with black text.

### Buttons
- **Primary:** Solid Gold with black text. No border.
- **Secondary:** Transparent with a 1px Gold border. Text is Gold.
- **Hover State:** Subtle scale-up (1.02x) with a soft outer glow in gold.

### Input Fields
Inputs are bottom-border only, using the neutral-gray. On focus, the border transitions to Gold and the label floats upward using the `label-caps` style.