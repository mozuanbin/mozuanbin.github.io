# Zuanbin MO Academic Website

This repository contains the Hugo source for Zuanbin MO's academic website at `mozuanbin.github.io`.

The site is intentionally small and maintainable:

- Main content: `content/_index.md`
- Papers: `data/papers.yaml`
- Talks and presentations: `data/presentations.yaml`
- Teaching: `data/teaching.yaml`
- Awards: `data/awards.yaml`
- CV: `static/files/cv.pdf`
- Styles: `assets/css/style.css`

## Local Preview

Install Hugo Extended, then run:

```powershell
hugo server --disableFastRender
```

## Production Build

```powershell
hugo --gc --minify
```

GitHub Actions deploys the site to GitHub Pages when changes are pushed to `main`.
