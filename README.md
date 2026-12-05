# Bridge video website

The public page contains only the video player. Version v14 explains *Trump Management in Double-Dummy Bridge: Trump Guarantees and the Cost of Drawing First*, by Te Niu and Jiahuizi Peng, in 9 minutes 55 seconds. It has English narration, embedded English subtitles, a contextual variable glossary, and an animated illustration of the draw-first restriction.

No framework, JavaScript, backend, API key, login or dependency installation is needed for viewers.

## Contents

- `dist/index.html`: the page.
- `dist/styles.css`: responsive layout.
- `dist/assets/bridge-explainer.mp4`: the final 1920 × 1080 video.
- `dist/assets/cover.png`: its approved cover.
- `render.yaml`: Render Static Site configuration.

Subtitles are already visible in the video itself, so a second caption layer is deliberately not enabled.

The video source, download link and poster use `?v=v14` so viewers receive the updated media rather than a cached earlier version.

## Preview locally

Open `dist/index.html` in a browser, or run the following command from this folder:

```powershell
python -m http.server 8000 --directory dist
```

Then open `http://localhost:8000`. The web page itself does not require Python; the command provides an optional local preview server.

## Deploy on Render

The existing public page is <https://game-coursework-video.onrender.com/>. It uses the existing repository <https://github.com/NIU-55383/game-coursework-video> and these static-site settings:

- Root directory: blank.
- Build command: `true`.
- Publish directory: `dist`.

Publish an update by pushing the verified website files to the existing repository's `main` branch, then confirm that the existing Render service deploys that commit. Keep the current service and its configuration.

Official setup references: [Static Sites](https://render.com/docs/static-sites), [Blueprint YAML Reference](https://render.com/docs/blueprint-spec).

## Coursework role

The website and video supplement the formal report. The coursework brief requires a report/conference paper or poster submitted on Canvas; it does not require a website or video.

The website and narrated video were prepared with AI assistance. The students should disclose the actual scope of AI use in their coursework, as required by the assignment.
