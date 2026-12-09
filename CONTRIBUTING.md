# Contributing

Thanks for helping. First time contributing? You are welcome here. Small steps are fine, and we will help you get
to the finish. A few rules keep the project small and easy to review:

1. **No dependencies and no build step.** Plain HTML, CSS and ES modules. If something truly needs a library,
   open an issue first.
2. **Nothing leaves the device.** No analytics, no remote fonts, no uploads. The Content Security Policy in
   `index.html` blocks network requests; keep it that way.
3. **Logic goes in modules without the DOM** (`src/sticker.js`, `src/audio.js`) so it can be tested with
   `npm test`. Every fix comes with a test that fails without it.
4. **Text goes in `src/i18n.js`**, in English and Spanish.
5. Small pull requests, one change each.

## How to take an issue

An issue labeled `good first issue` or `help wanted` is open to anyone. Comment that you are taking it and start,
no need to wait for approval. If you go quiet for two weeks, someone else can pick it up. A new idea starts with an
issue, so we agree on the approach before you write code.

## Ideas to start with

* Animated stickers: GIF or video to animated WebP under 500 KB.
* Export a sticker pack file for sticker apps.
* Outline color picker.
* OGG Opus output, so the sound arrives as a voice note.
