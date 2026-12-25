# Universal Music Player

![Project preview](docs/project-preview.webp)

Actual player interface using generated silent audio/video fixtures.

A TypeScript browser-based player for organizing multiple media sources for one musical piece. Supports selecting a piece and tab through URL parameters; the interface includes two video positions, audio groups/tracks and score display. Advanced YouTube, audio routing and synchronization features are experimental; see [PLAN.md](PLAN.md).

## Run locally

Node.js 18+ and npm.

```sh
npm install
npm run build
npm run serve
```

Open http://localhost:8000/?piece=Liszt-Liebesträume-No.3. Use `&tab=<tab-id>` to select a tab.

## Content

Each piece has a `config.json` (JSONC supported), with relative paths to audio, video and score images. Tabs contain videos, audio groups/tracks, score entries and playback defaults. Score line images use `score/<page>-<system>.png`; optional pre-generated visualizations use `<audio>.waveform.png` and `<audio>.spectrogram.png`. Ensure cross-origin media permits CORS.

Modify TypeScript under `src/` and build the JavaScript output; `npm run dev` watches changes.

[MIT License](LICENSE).
