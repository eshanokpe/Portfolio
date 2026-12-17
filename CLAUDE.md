# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Static personal portfolio site for Eshanokpe Daniel (Full-Stack / Mobile / IoT developer), deployed on Vercel at https://eshanokpe.vercel.app. Plain HTML/CSS/JS: no package.json, build step, linter or tests. To preview, open `index.html` in a browser or serve the folder (e.g. `python3 -m http.server`). Deployment happens by pushing to `main`.

## Architecture

The live page is self-contained in two files:

- `index.html`: all content (sections `#home`, `#skill`, `#experience`, `#projects`, `#contact`, footer) **plus all behavior in an inline `<script>` at the bottom**: the typing effect on `#wrd` (its word list lives there), hamburger menu toggle, IntersectionObserver that adds `.visible` to `.animate-on-scroll` elements, and smooth anchor scrolling with an 80px offset for the fixed header.
- `styles.css`: all styling (dark theme, `#0a0a0a` background, cyan `rgba(0,255,213,…)` accents, Electrolize font from Google Fonts). Font Awesome 6 is loaded from a CDN for icons.

Assets: `resume.pdf` at the repo root backs the "Download CV" button; `Photos/profile.jpg` is the profile photo (the image removes itself on load error, leaving the "ED" initials placeholder).

When changing the typing-effect roles or nav behavior, edit the inline script in `index.html` (there is no separate JS file). The footer year is set by the inline script.
