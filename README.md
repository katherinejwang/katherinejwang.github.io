# Personal Website

Minimal static site with an option-2 workflow:
- private development repo
- separate public deploy repo for GitHub Pages

## Local preview

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000`.

## Recommended repo layout (Option 2)

Use two GitHub repos:

1. Private dev repo (this repo), e.g. `personal-website-dev`
2. Public deploy repo `katherinejwang.github.io` (required for root Pages URL)

Important: if your current private repo is already named `katherinejwang.github.io`, rename it first in GitHub, then create a new public repo named `katherinejwang.github.io`.

## One-command deploy

This repo includes:

- `scripts/deploy-pages.sh`

The script exports a clean snapshot of the site (no git history) and force-pushes it to the public deploy repo.

Run deploy:

```bash
LIVE_REPO_URL=https://github.com/katherinejwang/katherinejwang.github.io.git ./scripts/deploy-pages.sh
```

Optional variables:

```bash
LIVE_REPO_URL=https://github.com/katherinejwang/katherinejwang.github.io.git ./scripts/deploy-pages.sh
CUSTOM_DOMAIN=www.example.com ./scripts/deploy-pages.sh
```

## GitHub Pages settings (public deploy repo)

In `katherinejwang/katherinejwang.github.io`:

1. `Settings` -> `Pages`
2. Source: `Deploy from a branch`
3. Branch: `main`, folder `/ (root)`

Live URL:

- `https://katherinejwang.github.io`
