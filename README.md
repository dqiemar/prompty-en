# Prompts

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![PWA](https://img.shields.io/badge/PWA-ready-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-enabled-222222?style=for-the-badge&logo=githubpages&logoColor=white)
![No dependencies](https://img.shields.io/badge/dependencies-0-2ea44f?style=for-the-badge)

A personal prompt library for AI. It runs right in the browser: no server, no sign-up, no build step. Data is stored locally in your browser (IndexedDB) and never leaves your device.

## Features

- Create, edit and delete prompts
- Delete with undo — a 5-second "Undo" toast instead of a confirmation dialog
- Tags and tag filtering, favorites
- Search across titles, text and tags
- Sorting: newest first, oldest first, by title, favorites first
- Blurred prompt text in cards with a fullscreen viewer on click (copy / download / close)
- Export all prompts to JSON and import by dropping `.txt`, `.md` or `.json` files
- Auto-save to a JSON file of your choice (File System Access API) and backup reminders
- Light, dark and auto theme
- Inter font with Cyrillic support, mobile-friendly layout
- PWA: installable as an app with offline support

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `Ctrl + Enter` / `Ctrl + S` | Save or publish the prompt |
| `N` | New prompt |
| `/` | Focus the search field |
| `Esc` | Close the viewer or editor |

## Run locally

Download the folder and open `index.html` in a browser.

Deploy to GitHub Pages:

1. Create a public repository.
2. Upload all files from this folder to the root of the `main` branch.
3. Go to Settings → Pages → Source: **Deploy from a branch** → Branch: `main`, folder `/ (root)` → Save.
4. The site will be available at `https://<username>.github.io/<repository>/`.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The app: markup, styles and logic |
| `manifest.webmanifest` | PWA manifest: name, icons, display mode |
| `sw.js` | Service worker: shell cache and offline mode |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | App icons |

## Storage

- Prompts — IndexedDB (`simpleai_prompts_en_db`)
- Theme — `localStorage` (`simpleai_theme_en_v1`)
- Legacy data in `localStorage` (`simpleai_prompts_en_v1`) is migrated to IndexedDB automatically on first launch
- Storage keys are namespaced with `_en_`, so the English version keeps its own library separate from the Russian version even when both are hosted under the same `username.github.io` domain
- Export to JSON before moving to another address: data is tied to the browser origin

## Tech

Plain HTML, CSS and JavaScript with no frameworks or bundlers. The only external dependency is the Inter font from Google Fonts (falls back to the system font if unavailable).
