# Spanish Vocab

An installable, **offline-capable** Spanish vocabulary trainer for English
speakers — a multiple-choice quiz PWA. Sister app to
[dutch-vocab](https://github.com/ack040/dutch-vocab), rebuilt for
**learning Spanish from English**.

## Features

- **2,440 words** across CEFR levels **A1–C1**, each with an English meaning and
  a short Spanish definition.
- **Four quiz modes**
  - Español → English (recognise Spanish words)
  - English → Español (recall the Spanish word)
  - Mixed (both directions, shuffled)
  - Español → Español (read a Spanish definition, pick the word)
- **Adaptive difficulty** — an optional placement test sets your level, then each
  round nudges the difficulty up or down toward a ~70% target and mixes words
  across nearby levels.
- **Per-user profiles** with a picker, so several learners share one device.
- **Practice-mistakes mode** — missed words are saved and can be drilled with
  priority; you can also add any option to your practice list manually.
- **Progress chart** — difficulty over time, drawn inline (no libraries).
- **Options** — hide "look-alike" words (Spanish spelled almost like their
  English meaning, e.g. *museo*, *argumento*, *organización*); nothing is deleted.
- **Fully offline** — a network-first service worker caches everything, so it
  works on the plane and updates on the next refresh when online.

## Running / deploying

It's a static site — no build step. Open `index.html` from a local static
server, or deploy with **GitHub Pages** (Settings → Pages → Deploy from a branch
→ `main` / root). The included `.nojekyll` file keeps Pages from touching the
assets.

## Tech

Vanilla JavaScript, HTML and CSS. Data lives in `data.js`; the quiz engine,
adaptive logic and UI are in `app.js`; offline caching is in `sw.js`.

Made by **RockStonePebble Studios**.
