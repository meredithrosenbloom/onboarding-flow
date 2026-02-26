# Mind Unlimited Onboarding Flow

## Overview

A single-page onboarding quiz for **Mind Unlimited** by The Mind Company. The flow guides users through a personalized 15-step funnel that introduces three apps (Elevate, Balance, Spark), collects user preferences, and leads to a subscription checkout.

## Deployment

Pushing to the `main` branch automatically deploys to GitHub Pages.

- **Live URL:** https://mindsnacks.github.io/marketing-files/
- **Repo:** mindsnacks/marketing-files (redirected from meredithrosenbloom/onboarding)

## Project Structure

```
index.html          — Entire app (HTML + CSS + JS in one file)
assets/
  elevate-icon.png  — Elevate app icon
  balance-icon.svg  — Balance app icon (inline SVG also used)
  spark-icon.svg    — Spark app icon (inline SVG also used)
  logo.svg          — The Mind Company / Mind Unlimited logo
.gitignore          — Ignores .idea/
```

## Architecture

Everything lives in `index.html` — no build tools, no frameworks. The file contains:

- **CSS** (top): Custom properties for TMC brand colors, all component styles, mobile responsive breakpoints
- **HTML** (middle): 15 screen divs (`#s1` through `#s15`), progress bar, exit modal, confetti container
- **JS** (bottom): Navigation (`go()`), animated ring charts (`animateScreen()`), option selection with auto-advance, dynamic content based on user choices, loading sequence, gift reveal, pricing toggle, countdown timer

## Screen Flow

| Step | ID   | Type | Description |
|------|------|------|-------------|
| 1    | s1   | Single-select (auto-advance) | Age range |
| 2    | s2   | Single-select (auto-advance) | Primary goal |
| 3    | s3   | Interstitial | Dynamic fact based on goal selection |
| 4    | s4   | Interstitial | TMC value proposition (3-app overview) |
| 5    | s5   | Multi-select (Continue button) | Areas to improve |
| 6    | s6   | App intro | Elevate (with dynamic "Recommended" badge) |
| 7    | s7   | App intro | Balance (with dynamic "Recommended" badge) |
| 8    | s8   | Single-select (auto-advance) | Training frequency |
| 9    | s9   | App intro | Spark (with dynamic "Recommended" badge) |
| 10   | s10  | Interstitial | Social proof + animated stat rings |
| 11   | s11  | Single-select (auto-advance) | Time preference |
| 12   | s12  | Interstitial | Outcomes + build plan CTA |
| 13   | s13  | Loading | Animated brain network analysis |
| 14   | s14  | Interactive | Gift box reveal (MIND40 code) |
| 15   | s15  | Checkout | Pricing toggle, free trial, CTA |

## Key Behaviors

- **Single-select screens** auto-advance 350ms after selection (no Continue button)
- **Multi-select screens** require a Continue button tap
- **Dynamic facts** on s3 update based on goal chosen in s2
- **Recommendation badges** on s6/s7/s9 appear based on multi-select answers in s5 (cognitive choices recommend Elevate, wellness choices recommend Balance, learning choices recommend Spark)
- **Animated ring charts** trigger when their screen becomes visible
- **Loading sequence** (s13) runs a timed 4-step animation, then auto-advances to s14
- **Exit intent** modal triggers on mouse leave (desktop) for steps 3-14

## Brand Colors

| Name   | Hex       | Usage |
|--------|-----------|-------|
| Blue   | `#2BA0FF` | Primary CTA, Elevate accent |
| Cyan   | `#73D4DA` | Balance accent |
| Green  | `#5EB91F` | Spark accent, success states |
| Pink   | `#FC97B8` | Decorative |
| Yellow | `#F2D427` | Gift code, badges |
| Orange | `#C95710` | Timer urgency |
| Purple | `#C8A9FC` | Decorative |

## Fonts

- **Fraunces** (serif) — Headlines, stat numbers
- **Inter** (sans-serif) — Body text, buttons, labels
