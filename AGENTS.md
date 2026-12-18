# Birthday Card Repository

This repo contains standalone interactive birthday cards built with HTML, CSS, and JavaScript. Cards open directly in a browser; there is no build step or package installation.

## Repository layout

- `bd.txt` is the working outline for the card being planned. It does not control the live site.
- `archive/` contains standalone card pages. Existing examples: `archive/legacy.html` (Balqis) and `archive/fakhrul25.html` (Fakhrul).
- `index.html` is the published homepage. It contains a full copy of the selected card, not a redirect. Check its title and compare it with the archive to identify the selected card; don't assume the newest archive is live.

## Start a new card

1. Write a fresh outline in `bd.txt`. Confirm the recipient, occasion, exact greeting and message, visual direction, and interaction flow before building.
2. Build a single self-contained `archive/<card-slug>.html` with a new, descriptive filename. Keep the working outline in `bd.txt`; do not create a matching `.txt` file in `archive/`. Preserve existing cards and outlines, and keep `index.html` untouched while drafting and previewing.

## Preview and testing

- Do not start a development server (including a local static file server) unless the user explicitly asks for one. For a requested preview, open the archived HTML directly in a browser instead.
- Do not run automated tests or browser automation unless the user explicitly asks for automated testing. A request to build or edit a card does not authorize either a server or automated testing.
- When the user requests testing, check the main interaction flow, mobile layout, keyboard navigation, and reduced-motion behavior. If the card has music or replay, check that playback starts only on request and that replay clears the card's state and stops playback. Report what was actually tested.

## Publish a card

Only publish when the user explicitly selects a card to host. **“Host [archive-file]” means copy the named archived HTML over `index.html`, commit it, push it, and verify the live page.** If the filename is missing or ambiguous, ask which card to publish.

1. Check the working tree, branch, and remote before editing. The deployment remote is `muhddaimann/birthday-card`; GitHub Pages is configured to publish from `main` → `/(root)`. Verify the source if deployment behaves unexpectedly; don't change the settings without a reason.
2. Copy the selected archive over `index.html` without moving or modifying the original. Verify that `index.html` matches the selected file byte-for-byte.
3. Stage `index.html` and the selected archived HTML if it is new or has changed. Leave `bd.txt`, `.DS_Store`, unrelated changes, and unpublished drafts out. Commit and push to `main` without force-pushing.
4. Check the [public homepage](https://muhddaimann.github.io/birthday-card/) after deployment to confirm it serves the selected card, not merely that the push succeeded. This live-page check is part of the publish request and does not require a local server or automated tests. Share the public URL and report whether deployment was verified or is still pending.

**Privacy:** This is a public repo. Pushed files in `archive/` can be opened by direct URL even when they are not the homepage. Keep private drafts and sensitive content local.
