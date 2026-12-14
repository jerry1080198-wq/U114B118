---
name: "山嵐手作茶飲 — Warm Roasted Oolong"
description: "Warm, appetizing mobile-first design system for an artisanal Taiwanese hand-shaken tea ordering experience."
---

## Overview

**山嵐手作茶飲 (Mountain Mist Craft Tea)** embodies the warmth of slow-roasted Taiwanese oolong, hand-stirred brown sugar, and freshly brewed high-mountain leaves. Designed for mobile self-ordering, the interface replaces cold, generic delivery lists with inviting, tactile cards, clear drink photography, and effortless category browsing.

The design style pairs **Soft Organic Pill** geometry with **Tonal Surface Layering**: warm parchment backgrounds (`#FFF8F6`) and roasted amber-terracotta primary actions (`#6F3312`) create an approachable, appetizing light-mode palette without heavy drop shadows or harsh borders.

## Colors

The palette is anchored by **Warm Roasted Oolong** (`#6F3312` primary, `#8C4A27` primary-container) for calls to action, selected category pills, and active cart bars. **Tea Leaf Green** (`#2E6F40`) serves as a fresh botanical accent for "黃金比例" (Golden Ratio) and "鮮榨 / 高山" highlights. Surfaces step gently from warm cream (`#FFF8F6`) to crisp white (`#FFFFFF`) cards so drink photography pops naturally.

```yaml
colors:
  accent: "#2E6F40"
  on-accent: "#FFFFFF"
  accent-container: "#E2F2E6"
  on-accent-container: "#164022"
  light:
    primary: "#6F3312"
    on-primary: "#FFFFFF"
    primary-container: "#8C4A27"
    on-primary-container: "#FFC9B0"
    secondary: "#7A5645"
    on-secondary: "#FFFFFF"
    secondary-container: "#FDCDB7"
    on-secondary-container: "#533527"
    tertiary: "#004C55"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#006671"
    on-tertiary-container: "#95E1ED"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FFF8F6"
    on-background: "#211A17"
    surface: "#FFF8F6"
    surface-dim: "#E5D7D2"
    surface-bright: "#FFF8F6"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#FFF1EB"
    surface-container: "#FAEBE5"
    surface-container-high: "#F4E5E0"
    surface-container-highest: "#EEE0DA"
    on-surface: "#211A17"
    surface-variant: "#F6DED4"
    on-surface-variant: "#53433C"
    outline: "#86736B"
    outline-variant: "#D9C2B8"
    inverse-surface: "#372F2B"
    inverse-on-surface: "#FDEEE8"
    inverse-primary: "#FFB693"
  dark:
    primary: "#FFB693"
    on-primary: "#552001"
    primary-container: "#8C4A27"
    on-primary-container: "#FFC9B0"
    secondary: "#EBBCA7"
    on-secondary: "#46291B"
    secondary-container: "#603F2F"
    on-secondary-container: "#FFDBCB"
    tertiary: "#87D2DF"
    on-tertiary: "#00363D"
    tertiary-container: "#006671"
    on-tertiary-container: "#95E1ED"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#19120F"
    on-background: "#EEE0DA"
    surface: "#19120F"
    surface-dim: "#19120F"
    surface-bright: "#403734"
    surface-container-lowest: "#130D0A"
    surface-container-low: "#211A17"
    surface-container: "#251E1B"
    surface-container-high: "#302825"
    surface-container-highest: "#3B332F"
    on-surface: "#EEE0DA"
    surface-variant: "#53433C"
    on-surface-variant: "#D9C2B8"
    outline: "#A18C84"
    outline-variant: "#53433C"
    inverse-surface: "#EEE0DA"
    inverse-on-surface: "#372F2B"
    inverse-primary: "#8F4C29"
```

## Typography

**Noto Sans TC** provides balanced, legible Traditional Chinese strokes for drink names, tasting notes, and category tabs, paired with **DM Sans** for clean numerals (`NT$ 65`) and **Spline Sans Mono** for order codes and rankings. Every display level above `32px` includes a `-mobile` counterpart.

```yaml
typography:
  display-lg:
    fontFamily: "Noto Sans TC"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 48px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Noto Sans TC"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Noto Sans TC"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 40px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Noto Sans TC"
    fontSize: 22px
    fontWeight: 700
    lineHeight: 30px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Noto Sans TC"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 26px
    letterSpacing: 0px
  title-md:
    fontFamily: "Noto Sans TC"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Noto Sans TC"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Noto Sans TC"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Noto Sans TC"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "DM Sans"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Noto Sans TC"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
```

## Layout & Spacing

The mobile layout uses a **Fluid Single-Column Grid** (`390px` base) with `16px` horizontal page margins and a `4px` base spacing grid. Horizontal carousels allow peeking of the next featured drink card (`12px` gap), while vertical menu rows maintain `12px` vertical rhythm and generous `16px` internal card padding. A sticky category bar and floating bottom cart dock (`z-30`) keep ordering effortless with one thumb, with `96px` bottom clearance on `<main>` so the last drink card is never obscured.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 28px
  page-margin: 16px
```

## Elevation & Depth

Hierarchy relies on **Tonal Surface Layering** rather than heavy drop shadows. The page canvas sits on `surface` (`#FFF8F6`), drink cards sit on `surface-container-lowest` (`#FFFFFF`) with a subtle `1px` `outline-variant` (`#D9C2B8`) hairline, and image containers use `surface-container-low` (`#FFF1EB`) for warm framing. The floating cart dock uses a soft tinted ambient shadow to separate cleanly from scrolling menu rows.

## Shapes

**Soft Organic Pill** geometry gives the interface a friendly, handcrafted feel. Featured and list drink cards use `rounded-xl` (`20px`), square drink thumbnails inside cards step down to `rounded-lg` (`14px`), and all category filter chips, rank badges, and "選擇規格" action buttons use `rounded-full` (`9999px`).

```yaml
rounded:
  sm: 8px
  DEFAULT: 12px
  md: 14px
  lg: 16px
  xl: 20px
  full: 9999px
```

## Motion & Micro-interaction

Interactions feel crisp and responsive, never sluggish. Category tab switches and button presses settle in `120ms`, while cart badge updates or sheet transitions ease out in `220ms`. Only `transform`, `opacity`, and color properties animate, honoring `prefers-reduced-motion`.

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

- **Tone of voice:** Warm, appetizing, and concise. Highlight tea origin, roasting/brewing craft, and texture ("手炒黑糖慢火熬煮", "海拔 1200 公尺高山茶葉") in under two short lines per card.
- **Terminology:** Use "選擇規格" for customizable drink actions, "黃金比例" for store-recommended sugar/ice presets, and "購物車" for the order summary dock.
- **Numbers & currency:** Always format prices as `NT$ 65` with `tabular-nums` so columns and totals align cleanly.
- **Empty & store info:** When search yields no drinks, show a friendly empty state with a single "顯示全部飲品" reset action. Keep store hours (`週一至週日 10:00 - 21:30`) and phone (`04-2631-8888`) accessible in the store info strip or footer.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Searchbar** → `@components/searchbar.html` — `searchbar-standard`, `searchbar-with-suggestions`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
