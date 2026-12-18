# Birthday Card Repository

This repo contains standalone interactive birthday cards built with HTML, CSS, and JavaScript. Cards open directly in a browser; there is no build step or package installation.

## Repository layout

- `bd.txt` is the working outline for the card being planned. It does not control the live site.
- `archive/` contains standalone card pages and, for new cards, their final outline snapshots. Existing examples: `archive/legacy.html` (Balqis) and `archive/fakhrul25.html` (Fakhrul).
- `index.html` is the published homepage. It contains a full copy of the selected card, not a redirect. Check its title and compare it with the archive to identify the selected card; don't assume the newest archive is live.

## Start a new card

1. Write a fresh outline in `bd.txt`. Confirm the recipient, occasion, exact greeting and message, visual direction, and interaction flow before building.
2. Save the final outline as `archive/<card-slug>.txt` and build a self-contained `archive/<card-slug>.html` with the same slug. Use a new, descriptive filename and preserve existing cards and outlines. Keep `index.html` untouched while drafting and previewing.
3. Open the archived HTML in a browser. Test the main interaction flow, mobile layout, keyboard navigation, and reduced-motion behavior. If the card has music or replay, test that playback starts only on request and that replay clears the card's state and stops playback. Report what was actually tested.

## Publish a card

Only publish when the user explicitly selects a card to host. **“Host [archive-file]” means copy the named archived HTML over `index.html`, commit it, push it, and verify the live page.** If the filename is missing or ambiguous, ask which card to publish.

1. Check the working tree, branch, and remote before editing. The deployment remote is `muhddaimann/birthday-card`; GitHub Pages is configured to publish from `main` → `/(root)`. Verify the source if deployment behaves unexpectedly; don't change the settings without a reason.
2. Copy the selected archive over `index.html` without moving or modifying the original. Verify that `index.html` matches the selected file byte-for-byte.
3. Stage only the intended files. Include the selected card and its outline snapshot if they need to be tracked; leave `.DS_Store`, unrelated changes, and unpublished drafts out. Commit and push to `main` without force-pushing.
4. Check the [public homepage](https://muhddaimann.github.io/birthday-card/) after deployment. Confirm it serves the selected card, not merely that the push succeeded. Share the public URL and report whether deployment was verified or is still pending.

**Privacy:** This is a public repo. Pushed files in `archive/` can be opened by direct URL even when they are not the homepage. Keep private drafts and sensitive content local.
