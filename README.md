# TEXU Labs

Partner-facing site for TEXU Labs.

Live: https://albertogilcordero.github.io/texulabs/

## Contents

| File | What it is |
|---|---|
| `index.html` | The whole site. Self-contained: markup, styles and scripts in one file. |
| `lockup.webp` | Horizontal logo lockup, used in the nav and footer. |
| `mark.webp` | Logo mark alone, used as the fallback when WebGL is unavailable. |
| `team-*.webp` | Founder portraits. |

## Notes

* Three.js r128 loads from cdnjs; everything else ships with the page.
* Two WebGL scenes: the rotating 3D mark in the hero, and the eight-step walkthrough.
* Both degrade to static content if WebGL fails, and all motion respects `prefers-reduced-motion`.
* The contact form has no backend yet. It validates and tells the visitor to email instead.
* `hello@texulabs.com` is a placeholder. Replace it before sharing the site widely.
