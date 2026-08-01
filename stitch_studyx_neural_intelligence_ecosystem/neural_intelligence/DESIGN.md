---
name: Neural Intelligence
colors:
  surface: '#0f1418'
  surface-dim: '#0f1418'
  surface-bright: '#353a3e'
  surface-container-lowest: '#0a0f13'
  surface-container-low: '#171c20'
  surface-container: '#1b2025'
  surface-container-high: '#262a2f'
  surface-container-highest: '#31353a'
  on-surface: '#dfe3e9'
  on-surface-variant: '#c2c6d8'
  inverse-surface: '#dfe3e9'
  inverse-on-surface: '#2c3136'
  outline: '#8c90a1'
  outline-variant: '#424655'
  surface-tint: '#b1c5ff'
  primary: '#b1c5ff'
  on-primary: '#002c72'
  primary-container: '#006bff'
  on-primary-container: '#fffcff'
  inverse-primary: '#0056d0'
  secondary: '#cfbdff'
  on-secondary: '#3a0093'
  secondary-container: '#5614c8'
  on-secondary-container: '#c2acff'
  tertiary: '#ddb7ff'
  on-tertiary: '#490080'
  tertiary-container: '#9c48eb'
  on-tertiary-container: '#fffcff'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#dae2ff'
  primary-fixed-dim: '#b1c5ff'
  on-primary-fixed: '#001847'
  on-primary-fixed-variant: '#0040a0'
  secondary-fixed: '#e9ddff'
  secondary-fixed-dim: '#cfbdff'
  on-secondary-fixed: '#22005d'
  on-secondary-fixed-variant: '#530dc6'
  tertiary-fixed: '#f0dbff'
  tertiary-fixed-dim: '#ddb7ff'
  on-tertiary-fixed: '#2c0051'
  on-tertiary-fixed-variant: '#6900b3'
  background: '#0f1418'
  on-background: '#dfe3e9'
  surface-variant: '#31353a'
typography:
  display-lg:
    fontFamily: Space Grotesk
    fontSize: 72px
    fontWeight: '700'
    lineHeight: 80px
    letterSpacing: -0.04em
  display-lg-mobile:
    fontFamily: Space Grotesk
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 44px
    letterSpacing: -0.02em
  headline-xl:
    fontFamily: Space Grotesk
    fontSize: 48px
    fontWeight: '600'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Space Grotesk
    fontSize: 32px
    fontWeight: '500'
    lineHeight: 40px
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
  label-caps:
    fontFamily: Geist
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.1em
  mono-data:
    fontFamily: Geist
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1440px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
---

## Brand & Style
The design system embodies a "Personal AI Learning Universe," shifting away from traditional academic tropes toward a high-performance, immersive AI operating system. The brand personality is hyper-intelligent, elite, and visionary. 

The aesthetic is rooted in **Futuristic Glassmorphism** and **Cyber-Minimalism**. It utilizes deep layers of transparency, liquid-glass surfaces, and precision-engineered neon edge lighting to simulate a weightless, three-dimensional digital environment. Every interaction should feel like navigating a neural network—fluid, responsive, and technologically advanced.

## Colors
The palette is centered on the "Void," using `background_void` for the primary canvas to ensure maximum contrast for glowing elements. 

- **Electric Blue (#006BFF):** Used for primary actions and active neural states.
- **Neon Violet & Cyber Purple:** Used for cognitive progress, AI insights, and decorative gradients.
- **Metallic Silver:** Reserved for high-fidelity typography and subtle borders.
- **Atmospheric Glows:** Use low-opacity radial gradients of the primary and secondary colors in the background to create a sense of deep space and "neural activity."

## Typography
The typography strategy contrasts technical precision with geometric character. **Space Grotesk** provides the "Neural" identity for headlines, while **Inter** ensures maximum legibility for complex learning materials. **Geist** is utilized for metadata and UI labels to reinforce the "Developer/AI OS" aesthetic.

- Use `display-lg` for hero statements and AI "Aha!" moments.
- Apply `label-caps` for section headers and system status indicators.
- Text on dark backgrounds should primarily use Metallic Silver (`#D1D5DB`) at 90% opacity for body text to reduce eye fatigue while maintaining a premium feel.

## Layout & Spacing
The layout follows a **Fluid Intelligence** model. Components do not feel "boxed in" but rather float within the void. 

- **Grid:** A 12-column system for desktop, shifting to a 4-column system for mobile.
- **Rhythm:** Use an 8px base unit. Large sections should be separated by significantly more whitespace (80px+) to maintain a "premium gallery" feel.
- **Safe Zones:** Ensure content containers have internal padding of at least 32px to support the glassmorphism aesthetic without content feeling cramped against edges.

## Elevation & Depth
Depth is the core of this design system. We use "Liquid Glass" as the primary material.

- **Level 1 (Deepest):** Background Void with subtle mesh gradients (Blue/Violet) at 5% opacity.
- **Level 2 (Panels):** Glass surfaces using `background: rgba(8, 8, 18, 0.6)` with a `backdrop-filter: blur(20px)`.
- **Level 3 (Interactive):** Elements with a 1px solid border of `rgba(209, 213, 219, 0.1)`. 
- **Neon Edge Lighting:** Active states should utilize a "box-shadow" that mimics a glow: `0 0 20px rgba(0, 107, 255, 0.3)`.
- **Shadows:** Avoid black shadows. Use highly diffused, color-tinted ambient shadows that match the surface's primary accent color.

## Shapes
Shapes are sleek and intentional. The standard `rounded-md` (0.5rem) is used for inputs and small buttons. For primary "Learning Hub" cards and main containers, use `rounded-xl` (1.5rem) to evoke a modern hardware feel, similar to high-end mobile devices or tablets.

Interactive elements like "Start AI Session" buttons may use pill-shaped (`rounded-full`) geometry to stand out as highly tactile, inviting components.

## Components
- **Buttons:** Primary buttons use a solid Electric Blue to Neon Violet gradient. Secondary buttons are "Ghost Glass"—transparent with a 1px Silver border and a subtle hover glow.
- **Glass Cards:** Must include a subtle top-down linear gradient (transparent to 5% opacity white) to simulate light hitting the top edge of the glass.
- **Neural Chips:** Small, semi-transparent labels used for categorization (e.g., "Quantum Physics," "AI Analysis"). These should have a glow-dot indicator to show "Live" processing.
- **Input Fields:** Minimalist under-lines or fully recessed glass wells. Focus states trigger a 1px Neon Violet border glow.
- **Holographic Lists:** List items separated by low-opacity horizontal rules. On hover, the entire list item should gain a subtle background tint and a vertical "active" bar on the left edge.
- **Progress Orbs:** Instead of standard bars, use circular, glowing "Neural Nodes" that pulse as the user completes learning modules.