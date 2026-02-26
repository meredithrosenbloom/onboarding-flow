# Mind Unlimited Onboarding Flow

## Overview

A single-page onboarding quiz for **Mind Unlimited** by The Mind Company. The flow guides users through a personalized 15-step funnel that introduces three apps (Elevate, Balance, Spark), collects user preferences, and leads to a subscription checkout.

## Deployment

Pushing to the `main` branch automatically deploys to GitHub Pages. No build step required.

- **Live URL:** https://mindsnacks.github.io/marketing-files/
- **Repo:** mindsnacks/marketing-files (redirected from meredithrosenbloom/onboarding)

## Project Structure

```
index.html                          — Entire app (HTML + CSS + JS in one file)
CLAUDE.md                           — This file (project instructions)
.gitignore                          — Ignores .idea/
assets/
  elevate-icon.png                  — Elevate app icon
  balance-icon.svg                  — Balance app icon (inline SVG also used)
  spark-icon.svg                    — Spark app icon (inline SVG also used)
  logo.svg                          — The Mind Company / Mind Unlimited logo
  elevate-app-preview.webm          — Elevate app demo video
  balance-app-preview.webm          — Balance app demo video
  spark-app-preview.webm            — Spark app demo video
  fonts/
    Graphik-Light.ttf               — Graphik 300
    Graphik-Regular.ttf             — Graphik 400
    Graphik-RegularItalic.ttf       — Graphik 400 italic
    Graphik-Medium.ttf              — Graphik 500
    Graphik-Semibold.ttf            — Graphik 600
    Graphik-Bold.ttf                — Graphik 700
```

## Architecture

Everything lives in `index.html` — no build tools, no frameworks. The file contains:

- **CSS** (top): @font-face declarations for Graphik, CSS custom properties for TMC brand colors, all component styles, animations, mobile responsive breakpoints
- **HTML** (middle): 15 screen divs (`#s1` through `#s15`), progress bar, exit modal, confetti container, ambient particles
- **JS** (bottom): Navigation (`go()`), animated ring charts (`animateScreen()`), option selection with auto-advance and click ripple, dynamic content based on user choices, loading sequence, gift reveal, pricing toggle, countdown timer, ambient particle generator

## Screen Flow

| Step | ID   | Type | Description |
|------|------|------|-------------|
| 1    | s1   | Single-select (auto-advance) | Age range |
| 2    | s2   | Single-select (auto-advance) | Primary goal |
| 3    | s3   | Interstitial | Dynamic fact based on goal selection |
| 4    | s4   | Interstitial | TMC value proposition (3-app overview) |
| 5    | s5   | Multi-select (Continue button) | Areas to improve |
| 6    | s6   | App intro | Elevate with video preview |
| 7    | s7   | App intro | Balance with video preview |
| 8    | s8   | Single-select (auto-advance) | Training frequency |
| 9    | s9   | App intro | Spark with video preview |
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
- **App preview videos** autoplay muted and loop on app intro screens
- **Animated ring charts** trigger when their screen becomes visible
- **Loading sequence** (s13) runs a timed 4-step animation, then auto-advances to s14
- **Exit intent** modal triggers on mouse leave (desktop) for steps 3-14
- **Ambient particles** float in the background across all screens

## Brand Guidelines

### Typography
- **Graphik** (sans-serif) — Used everywhere. Brand typeface per The Mind Company guidelines.
- Weights used: Light (300), Regular (400), Medium (500), Semibold (600), Bold (700)
- Headlines: white (#FFFFFF), bold weight
- Subtext/supporting copy: cyan/teal (#73D4DA) with reduced opacity, per brand "Type & Color" guidelines

### Colors

| Name   | Hex       | Usage |
|--------|-----------|-------|
| Blue   | `#2BA0FF` | Primary CTA, Elevate accent, main interactive color |
| Cyan   | `#73D4DA` | Balance accent, subtext/supporting copy color |
| Green  | `#5EB91F` | Spark accent, success states, recommendation badges |
| Pink   | `#FC97B8` | Decorative accents |
| Yellow | `#F2D427` | Gift code reveal, "Best Value" badge |
| Orange | `#C95710` | Timer urgency |
| Purple | `#C8A9FC` | Decorative accents |
| Black  | `#0A0A0B` | Background |

### Animations

The flow uses rich motion throughout to match the quality of the loading screen:
- Progress bar shimmer sweep
- Option selection: radial blue glow ripple from click point + checkmark bounce
- CTA buttons: breathing glow pulse + periodic shine sweep
- Fact card emoji: gentle floating bob
- App video frames: pulsing blue glow
- Gift box: wobble/shake to invite tapping
- Free trial banner: shimmer sweep
- Timer: opacity pulse for urgency
- Background: 20 ambient floating colored particles
