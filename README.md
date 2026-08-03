# Night Shift Desk

A lightweight front-end tool that helps freelancers drafting Fiverr buyer replies and tracking order steps for **AI voice dubbing** and **translation** gigs.

Built as a personal productivity tool while running AI dubbing (ElevenLabs) and Urdu/English/Arabic translation services on Fiverr.

## Live Demo

[Add your GitHub Pages link here after deployment]

## Features

- **Reply Composer** — pick a common buyer scenario (pricing inquiry, revision request, delay notice, delivery message) and get an editable, ready-to-personalize draft.
- **Order Checklist** — step-by-step checklists for dubbing and translation orders, so nothing gets missed between receiving a brief and delivering the final file.
- 100% client-side — no backend, no data storage, nothing leaves the browser.

## Why this exists

Freelancers on Fiverr answer the same 4-5 types of buyer messages constantly (inquiry, revision, delay, delivery) and follow the same production checklist per order. This tool speeds up that repetitive part so more time goes into the actual dubbing/translation work.

**Important:** This tool does **not** connect to Fiverr, automate sending messages, or scrape/interact with Fiverr's platform in any way. It only generates text locally that the user can copy and paste themselves, in line with Fiverr's Terms of Service.

## Tech Stack

- React 18 (via CDN, no build step)
- Vanilla CSS
- Single-file deployment (`index.html`)

## Running locally

Just open `index.html` in a browser — no install or build step required.

To deploy on GitHub Pages:
1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Set source to the `main` branch, root folder.
4. Your live link will appear at `https://<username>.github.io/night-shift-desk/`.

## Author

Abu Bakar Saddique — Software Engineering student, freelance AI voice dubbing & translation specialist (Urdu / English / Arabic).
