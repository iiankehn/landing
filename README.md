# Iian Kehn

This repository contains [Iian's personal website](https://www.iiankehn.com/). It introduces the person behind CORE and makes it easy to find the projects he is actively working on.

## Pages

- Home (`index.html`): a short introduction.
- Projects (`projects.html`): Slate Forge Web, a local-first writing and document app, and CORE, an independent technology publication.
- About (`about.html`): more about Iian and his Threads profile.

The site uses a modern interpretation of Metro: expressive typography, flat project tiles, black surfaces and a warm amber accent. It is intentionally dark-only and works across screen sizes.

## Development

There is no framework, package installation, database or build step. Shared styles live in `assets/site.css`.

```sh
python3 -m http.server 8000
```

Preview at http://localhost:8000. Check the navigation and project links before publishing. GitHub Pages serves the repository root from `main`; preserve `CNAME` and the existing public URLs.

## Current projects

- [Slate Forge Web](https://slate-web.iiankehn.com/) ([source](https://github.com/iiankehn/slate-forge-web))
- [CORE](https://core.iiankehn.com/) ([source](https://github.com/iiankehn/coredotcom))

For project-specific decisions and release status, use each project's own repository.
