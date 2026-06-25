# AGENTS.md

## Project overview

This repository is a **static HTML site** with no build step, package manager, or backend. Pages are standalone `.html` files in the repo root:

| File | Description |
|------|-------------|
| `home.html` | WPS 365 家校协同场景解决方案 landing page |
| `demo.html` | 新东方 & 宝洁 AI 项目落地经验分享 |
| `models.html` | AI models showcase page |
| `chrome_store_privacy_policy.html` | Chrome Web Store privacy policy |

Styling uses **Tailwind CSS via CDN** (`https://cdn.tailwindcss.com`). No local `node_modules` or bundler is required.

## Cursor Cloud specific instructions

### Running the site locally

Start a static file server from the repository root:

```bash
python3 -m http.server 8000
```

Then open:

- http://localhost:8000/home.html (main landing page)
- http://localhost:8000/demo.html
- http://localhost:8000/models.html
- http://localhost:8000/chrome_store_privacy_policy.html

The root URL (`http://localhost:8000/`) lists all files via directory index.

### Lint / test / build

There is no linter, test suite, or build command in this repository. Verification is manual or via HTTP checks (e.g. `curl -s -o /dev/null -w "%{http_code}" http://localhost:8000/home.html` should return `200`).

### Development notes

- **No hot reload**: after editing HTML, refresh the browser; the Python server serves files as-is.
- **Network required for full styling**: Tailwind and some fonts load from CDNs; offline viewing will show unstyled content.
- **Long-running server**: use tmux for `python3 -m http.server` so the session can be inspected or reused across agent turns.
