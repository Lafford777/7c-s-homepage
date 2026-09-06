# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm install      # install dependencies
npm run dev      # start dev server at http://localhost:5173
npm run build    # production build to dist/
npm run preview  # preview the production build
```

There is no test suite, linter, or formatter configured.

## Architecture

A single-page personal homepage built with Vue 3 + Vite. The UI is in Chinese.

- **Content is fully data-driven.** All page content lives in `src/data/*.json` (`profile`, `education`, `experience`, `projects`, `portfolio`, `publications`, `skills`). To change what the site displays, edit these JSON files — do not hardcode content into the template. `App.vue` imports each JSON file directly and renders sections by `v-for`-ing over the arrays/objects.
- **`src/App.vue` is the entire application** — one `<script setup>` component containing all markup, logic, and global `<style>`. There is no router and no component decomposition. `src/main.js` just mounts it.
- **`src/data/index.js` and `src/components/HelloWorld.vue` are unused** leftovers (the Vite scaffold and a re-export barrel that `App.vue` bypasses). Prefer editing `App.vue` and the JSON files directly.

### Theming

Dark/light theme is a custom system, not a library:
- `themeMode` cycles `system → light → dark` on toggle. `currentTheme` resolves `system` against `prefers-color-scheme`.
- The active theme is applied by setting the `theme` attribute on `<html>` (`document.documentElement`). CSS variables under `:root` and `[theme=dark]` in `App.vue`'s `<style>` drive all colors.
- Monochrome SVG icons are recolored for dark mode via a CSS `filter` on `[theme=dark] .social-icon img` (and similar selectors), not by swapping files.

### Static assets

- Files in `public/` are served at the site root. JSON fields reference them by absolute path (e.g. `"avatar": "/images/avatar.jpg"`, logos at `/images/edu/...`, theme/social icons at `/icons/...`). Add images to `public/images/` and reference them the same way.
- `src/assets/` holds build-bundled assets, but the JSON-referenced images use `public/` paths.

## Deployment

Deployed as a static site on Vercel (push to GitHub, import repo, deploy). `npm run build` output in `dist/` is what gets served.

## Notes

- `LoveIt-master/` is a vendored Hugo theme used only as a design/style reference; it is gitignored and not part of the build.
