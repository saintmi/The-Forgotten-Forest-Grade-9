# The Forgotten Forest — Grade 9

Static HTML English learning activity for Grade 9.

## Live assets
All four Gemini TTS MP3 files are committed in `assets/` and referenced by `index.html`.

- `assets/mission2-clue-01.mp3`
- `assets/mission2-clue-02.mp3`
- `assets/mission2-clue-03.mp3`
- `assets/mission5-listening-story.mp3`

The audio files were fetched back from GitHub and validated with ffprobe. The browser HTML references the MP3 paths.

## Deploy
- Vercel project: `the-forgotten-forest-grade-9`
- GitHub Pages workflow: `.github/workflows/pages.yml`

To enable GitHub Pages, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**. The workflow then publishes the static site on pushes to `main`.
