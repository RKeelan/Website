# AGENTS.md

This file provides guidance to AI coding agents working in this repository.

## Project Overview

Personal website built with Astro (static site generation) and deployed to GitHub Pages at https://rkeelan.com.

## Commands

- `bun run dev` / `bun start` — local dev server (localhost:4321)
- `bun run build` — production build to `./dist/`
- `bun run preview` — preview production build locally
- `bun run lint:pkg` — check that `package.json` pins exact dependency versions

No test commands are configured.

## Architecture

This is a minimal Astro static site. The key pieces:

- **`src/layouts/Layout.astro`** — single shared layout with JSON-LD structured data (Person schema), favicon links, and nav. Accepts `title` and `canonicalPath` props.
- **`src/pages/`** — Markdown content pages using Astro's file-based routing. Stories live under `src/pages/stories/`.
- **`public/css/styles.css`** — all styling lives in a single static CSS file (not processed by Astro).
- **`astro.config.mjs`** — configured for static output, `trailingSlash: "never"`, `build.format: "file"` (generates `.html` files, not directories).

## Deployment

Pushes to `main` trigger a GitHub Actions workflow (`.github/workflows/deploy.yml`) that builds and deploys to GitHub Pages using `withastro/action@v6` on Bun 1.4.3 (Node.js 22 is also installed).

After every deploy, wait for the workflow to finish, then open https://rkeelan.com in Chrome. Check the home page and every page the change affects, looking at how they render and for console errors and failed requests. If Chrome automation can't take screenshots, take them with headless Chrome. Report what was checked and what wasn't.

## Public repository

This repository is public, as part of a portfolio. Everything in it, including commit messages, issues and pull requests, is held to the standard of professional open-source work.

- Write for any developer. Refer to roles ("the maintainer", "the user") rather than to people by name.
- Keep working material (agents' notes, plans, state files and handoffs) out of tracked files. Put it in an issue, the PR description or an untracked file.
- Keep private information out, such as paths from the maintainer's machines, machine or network names, email addresses, and names of people the maintainer knows.
