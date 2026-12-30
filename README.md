# VIXOMIXO3D AI Cartoon Studio — Starter

This is a responsive, static starter website for a public AI cartoon-video studio.

## Run locally
Open `index.html` in a browser.

## Publish free (static frontend)
You can deploy the folder to a static host such as GitHub Pages or Cloudflare Pages.

## Important limitation
This starter is a frontend prototype. It collects a prompt and downloads a project brief. It does NOT generate or render video/audio yet.

To add real generation, build a server-side backend that:
1. validates prompts and applies rate limits,
2. calls a video-generation provider,
3. generates narration and music using licensed services/assets,
4. stores outputs and returns a job status,
5. protects API keys on the server (never put secret keys in browser JavaScript).

A genuinely unlimited, fully automated video generator is not realistically available at zero cost; providers usually have quotas or paid usage.
