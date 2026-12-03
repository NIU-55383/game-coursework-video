# Bridge video website

The public page contains only the video player. The video is the full article explanation, 9 minutes 47.292 seconds, with English narration, embedded English subtitles, and a contextual variable glossary.

No framework, JavaScript, backend, API key, login or dependency installation is needed for viewers.

## Contents

- `dist/index.html`: the page.
- `dist/styles.css`: responsive layout.
- `dist/assets/bridge-explainer.mp4`: the final 1920 × 1080 video.
- `dist/assets/cover.png`: its approved cover.
- `render.yaml`: Render Static Site configuration.

Subtitles are already visible in the video itself, so a second caption layer is deliberately not enabled.

## Preview locally

Open `dist/index.html` in a browser, or run the following command from this folder:

```powershell
python -m http.server 8000 --directory dist
```

Then open `http://localhost:8000`. The web page itself does not require Python; the command provides an optional local preview server.

## Deploy on Render

Put this folder's contents in a Git repository. In the Render dashboard choose **New → Static Site**, connect that repository, and use:

- Root directory: leave blank when this folder is the repository root. If the repository contains both coursework folders, set the root directory to `website`.
- Build command: `true`.
- Publish directory: `dist`.

Alternatively, create a Render Blueprint from `render.yaml` at the repository root. If deploying a repository containing both folders, use the dashboard settings above or put the Blueprint in that repository's root with `rootDir: website`.

Official setup references: [Static Sites](https://render.com/docs/static-sites), [Blueprint YAML Reference](https://render.com/docs/blueprint-spec).

This folder is prepared for deployment. No Render service or Git repository is created by merely opening the login page.

## Coursework role

The website and video supplement the formal report. The coursework brief requires a report/conference paper or poster submitted on Canvas; it does not require a website or video.

The website and narrated video were prepared with AI assistance. The students should disclose the actual scope of AI use in their coursework, as required by the assignment.
