# 🐯 A Tribute to Tigger

A playful single-page web tribute to Tigger, the bouncing tiger from A. A. Milne's *Winnie the Pooh*.

**Live site:** https://highviewone.github.io/TiggerWinnieThePooh/ (GitHub Pages, deployed from `master`)

## Overview

A small, self-contained fan page celebrating everything that makes Tigger Tigger — built in plain HTML and CSS (plus a few lines of JavaScript for the scroll-in effect) with no dependencies or build step.

## Tech stack

Vanilla HTML / CSS / JS — zero dependencies (fonts load from Google Fonts).

```
index.html           # the tribute page
Tigger.jpg           # hero image
favicon.svg          # site icon
apple-touch-icon.png # home-screen icon for iPhone/iPad
```

## Running locally

Open `index.html` in any browser, or serve the folder:

```bash
python -m http.server 8000
# then open http://localhost:8000
```

## Editing notes

- **Publishing:** GitHub Pages serves `master`, so every push to `master` goes live.
- **Content:** keep quotes and facts to ones that can be sourced (the songs, the films, or *The House at Pooh Corner*).
- **Scroll-in effect:** add new sections inside `<main>` with `class="section-inner reveal"`. Sections are hidden only when JavaScript runs, and they are all shown for printing.
- **Colours:** use `--amber` / `--orange-text` for small text (they meet WCAG AA contrast); `--orange` is for large or decorative use only.
- **Accessibility:** mark decorative emoji with `aria-hidden="true"` and respect `prefers-reduced-motion` for any new animation.
- **Link previews:** the Open Graph tags in `<head>` use the absolute Pages URL; update them if the repo is renamed.
