---
title: "Status Board"
source: "https://github.com/HansHugli/statusboard"
summary: "One web page that reads the official status feeds of a list of online services and shows which ones are having trouble."
updated: "2026-11-27"
---

# Status Board

## What it does

Status Board is a single web page that shows whether online services are having trouble. It reads the status feed each service publishes about itself, straight from the browser, and shows each one as working, under maintenance, minor trouble, major trouble, down or unknown, grouped by kind of service. There is no server. It is a static site written in TypeScript, built with Vite and published on GitHub Pages at https://hanshugli.github.io/statusboard/.

## Features

- **Official feeds**: the services listed in its config (`src/services.ts`) are read from their own status feeds: a hosted status page summary for most, and the feeds Slack and Google publish for theirs.
- **Groups**: services are shown under headings such as AI, Building software, Cloud, Work, Social and play, and Shops and payments; services you add go under Mine.
- **Link-only services**: a few services have no feed a web page may read; they get links to their status page only.
- **Refresh**: checks again every minute while the page is in view, when you come back to it, and when the device goes back online.
- **Downdetector links**: each service has a link that opens its Downdetector page in your browser; the board never reads Downdetector.
- **Choose services**: untick what you do not care about, and add your own with a name, a web address and, if you like, a Downdetector address.
- **Your own services**: if a status feed is found at the address the board reads it; if not, it only checks that the website answers from your device.

## How to run it

- Use: open https://hanshugli.github.io/statusboard/ in any browser.
- One-time setup for development: `npm install` (Node 24 or newer).
- Run locally: `npm run dev` (a local Vite server); `npm run preview` serves a finished build.
- Check: `npm run check` runs the TypeScript typecheck and the tests (`npm test`, Node's test runner on `src/feeds.test.ts`, which covers reading the feeds).
- Build: `npm run build` writes the site to `dist/`.
- Publish: every push to `main` builds and publishes the site with GitHub Actions (`.github/workflows/pages.yml`). `npm run ship` checks, cuts a release (version, changelog, tag), builds and pushes.
- Code: `src/services.ts` is the list, `src/feeds.ts` reads the feeds, `src/main.ts` is the page.

## Where its data lives

- The services you untick and the ones you add are kept in your browser's local storage (keys starting with `statusboard.`). Nothing is kept on a server, and nothing is shared between devices.
- In git: the page, the code, the service list and the publish workflow. Not in git: `dist/` and `node_modules/`.
- The service list in `src/services.ts` is public, so nothing personal belongs there.

## Limits and privacy

- The browser fetches each service's feed directly, so each service sees a request from your device. A service you add is also asked from your device.
- For a service without a feed, "the website answers" does not prove that signing in or the service itself works.
- The board shows only what each service says about itself in its feed.
- Downdetector is not read: it does not allow programs to read its pages.
- No accounts, no tracking, no server of its own.
- The repo and the site are public.
