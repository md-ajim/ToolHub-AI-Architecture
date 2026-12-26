# Brand & Repository Imagery

| Asset | Dimensions | Purpose |
|---|---|---|
| [`social-preview.png`](social-preview.png) | 1280 × 640 | GitHub repository social preview |
| [`readme-hero-light.png`](readme-hero-light.png) | 1600 × 450 | README hero — light color scheme |
| [`readme-hero-dark.png`](readme-hero-dark.png) | 1600 × 450 | README hero — dark color scheme |

The hero pair is connected to the root [`README.md`](../../README.md) through a `<picture>` element with `prefers-color-scheme`, so GitHub renders the matching variant automatically.

## Social preview upload

GitHub does not expose an API for the social preview field. After pushing this directory, open the repository on GitHub and go to:

**Settings → General → Social preview → Edit → Upload an image…** → select `docs/branding/social-preview.png`.

## Design notes

- Real ToolHub-AI product screens: **AI Image Editor** (crop workspace) and **AI Workspace** (streaming chat).
- Typography: Inter (display/body) and JetBrains Mono (labels/metadata).
- Palette: midnight navy `#060817`, electric blue `#38BDF8`, indigo `#818CF8`, violet `#C084FC`.
- No account identifiers, emails, credentials, or third-party logos are shown.
