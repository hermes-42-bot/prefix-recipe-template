# prefix-recipe-template

A **GitHub Template** repository for building and publishing cross-platform `conda`/`pixi` packages using [rattler-build](https://rattler-build.prefix.dev) and [prefix.dev](https://prefix.dev).

## Quick Start

1. Click **"Use this template"** at the top of the page.
2. Replace the placeholder metadata in `recipe/recipe.yaml`.
3. Add your build/source logic.
4. Create a release on GitHub to trigger publishing.

## Setup

### 1. Configure your prefix.dev channel

Replace `<CHANNEL>` in `.github/workflows/publish.yml` with your actual prefix.dev channel name:

```yaml
rattler-build upload prefix -c YOUR_CHANNEL_NAME "${pkg}"
```

### 2. Enable Trusted Publishing (OIDC) — Recommended

The simplest and most secure way to publish. No API secrets needed.

1. Go to your channel settings on [prefix.dev](https://prefix.dev).
2. Add a **Trusted Publisher** pointing to this repository.
3. Ensure your workflow has `id-token: write` (already included in `publish.yml`).

### 3. Alternative: API Key

If you prefer a long-lived token, set `RATTLER_AUTH_FILE` or use the `--api-key` flag. See the [rattler-build auth docs](https://prefix-dev.github.io/rattler-build/latest/authentication_and_upload/).

## Local Build (optional)

Install `rattler-build` (e.g. via `pixi global install rattler-build`), then:

```bash
rattler-build build --recipe recipe/recipe.yaml
```

Packages will appear in `output/`.
