---
name: "Cotton Hub — Family Cotton Storefront"
description: "Crisp, tailored, family-first e-commerce design system for Cotton Hub (cottonhub.ae), pairing deep indigo denim and warm amber accents on breathable cotton-white surfaces."
---

## Overview

Cotton Hub is a family-oriented cotton clothing retailer based in Ajman, UAE, serving Men, Women, Boys, Girls, and Baby & Toddler with everyday breathable cotton apparel, homewear, and value multipacks. The design system elevates the storefront from a cluttered template into a calm, tactile, trustworthy editorial shopping experience—combining **Corporate / Modern** structure with **Minimalism**'s breathing room.

The UI should feel honest, dependable, and effortless to scan for busy parents and everyday shoppers across the Emirates.

## Colors

The palette pairs **Deep Indigo Denim** (`#022448` / `#1E3A5F`) for primary navigation, headings, and primary actions with **Warm Amber** (`#904D00` / `#D97707`) for savings badges, multipack highlights, and seasonal promotions, grounded on crisp cotton-white surfaces (`#FAF9FC` / `#FFFFFF`).

- **Primary:** Deep Indigo anchors brand trust, primary CTAs, and active category states.
- **Secondary:** Warm Amber signals value packs, promotional discounts, and Tabby/Tamara split-pay highlights without visual noise.
- **Neutral Surfaces:** Subtle cool-cotton surface steps (`surface` → `surface-container-low` → `surface-container`) separate product cards and department bands cleanly.

```yaml
colors:
  accent: "#D97707"
  success: "#15803D"
  warning: "#B45309"
  light:
    primary: "#022448"
    on-primary: "#FFFFFF"
    primary-container: "#1E3A5F"
    on-primary-container: "#FFFFFF"
    secondary: "#904D00"
    on-secondary: "#FFFFFF"
    secondary-container: "#FFEDE3"
    on-secondary-container: "#4D2600"
    tertiary: "#341F00"
    on-tertiary: "#FFFFFF"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FAF9FC"
    on-background: "#1A1C1E"
    surface: "#FAF9FC"
    surface-dim: "#DAD9DD"
    surface-bright: "#FAF9FC"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F4F3F7"
    surface-container: "#EEEDF1"
    surface-container-high: "#E9E7EB"
    surface-container-highest: "#E3E2E6"
    on-surface: "#1A1C1E"
    surface-variant: "#E0E2EB"
    on-surface-variant: "#43474E"
    outline: "#74777F"
    outline-variant: "#C4C6CF"
    inverse-surface: "#2F3033"
    inverse-on-surface: "#F1F0F4"
    inverse-primary: "#ADC8F5"
  dark:
    primary: "#ADC8F5"
    on-primary: "#133155"
    primary-container: "#1E3A5F"
    on-primary-container: "#D5E3FF"
    secondary: "#FFB77D"
    on-secondary: "#4D2600"
    secondary-container: "#904D00"
    on-secondary-container: "#FFDCC3"
    tertiary: "#EDBF7F"
    on-tertiary: "#452B00"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#121316"
    on-background: "#E3E2E6"
    surface: "#121316"
    surface-dim: "#121316"
    surface-bright: "#38393C"
    surface-container-lowest: "#0D0E11"
    surface-container-low: "#1A1C1E"
    surface-container: "#1E2022"
    surface-container-high: "#292A2D"
    surface-container-highest: "#343538"
    on-surface: "#E3E2E6"
    surface-variant: "#43474E"
    on-surface-variant: "#C4C6CF"
    outline: "#8E9199"
    outline-variant: "#43474E"
    inverse-surface: "#E3E2E6"
    inverse-on-surface: "#2F3033"
    inverse-primary: "#455F87"
```

## Typography

Cotton Hub pairs **Fraunces** for warm, editorial display headlines with **Plus Jakarta Sans** for crisp UI navigation, product titles, and body copy, and **JetBrains Mono** for tabular AED prices, discount percentages, and SKU codes. Every display or headline level above `32px` defines a `-mobile` counterpart.

```yaml
typography:
  display-lg:
    fontFamily: "Fraunces"
    fontSize: 48px
    fontWeight: 600
    lineHeight: 54px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Fraunces"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 38px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Fraunces"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 42px
    letterSpacing: -0.25px
  headline-lg-mobile:
    fontFamily: "Fraunces"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.2px
  headline-md:
    fontFamily: "Fraunces"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 21px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.25px
  label-sm:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.3px
  mono-md:
    fontFamily: "JetBrains Mono"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
```

## Layout & Spacing

The storefront uses a **Fixed-Max-Width 12-Column Grid** (`max-w-7xl` / `1280px` container) on desktop with `24px` gutters and `32px` outer page margins, collapsing cleanly to a 2-column product grid and single-column hero on mobile (`16px` gutters). A strict `8px` base rhythm (`4px` half-step for tight badge padding) keeps every card, header, and section aligned. Section vertical spacing stays generous (`64px`) so product photography breathes.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  page-margin: 32px
```

## Elevation & Depth

Hierarchy relies on **Low-Contrast Outlines & Tonal Layers** rather than heavy drop shadows. Product cards sit on `surface-container-lowest` (`#FFFFFF`) framed by crisp `1px` `outline-variant` (`#C4C6CF`) borders, while category bands alternate with `surface-container-low` (`#F4F3F7`). Interactive hover states darken the border slightly and apply a subtle `1px` lift without blurred shadow halos.

## Shapes

A **Crisp Tailored Grid** shape language: `6px` (`DEFAULT`) radius for buttons, inputs, and product cards, `4px` (`sm`) for discount badges and size chips, and `full` (`9999px`) reserved strictly for color swatches and wishlist icon buttons.

```yaml
rounded:
  sm: 4px
  DEFAULT: 6px
  md: 8px
  lg: 12px
  full: 9999px
```

## Motion & Micro-interaction

Motion is crisp and purposeful. Button hovers, swatch selections, and quick-add feedback settle in `120ms` (`ease-out`), while category drawers and cart panels enter in `220ms` with a gentle deceleration curve. Never animate layout properties; only animate `transform`, `opacity`, and `color`/`border-color`.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Warm, practical, and family-trustworthy—speaking to quality cotton comfort, breathable fits, and everyday value without hype or fashion jargon.
- **Capitalisation:** Title Case for department names and primary navigation (`Men`, `Women`, `Boys`, `Girls`, `Baby & Toddler`, `Home & Bath`); Sentence case for product descriptions, trust promises, and helper copy.
- **Button and action labels:** Clear verb phrases (`Shop Family Essentials`, `Add to Bag`, `Explore Multipacks`, `Select Size`).
- **Numbers and currency:** Always format prices as `AED XX.XX` (or `AED XX`) with `tabular-nums`, and show original strikethrough prices beside sale prices when discounted.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Searchbar** → `@components/searchbar.html` — `searchbar-standard`, `searchbar-with-suggestions`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
