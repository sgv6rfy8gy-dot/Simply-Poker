# Simply Poker

Heads-up Texas Hold'em against the dealer. Plain HTML, no build step.

## Publish on GitHub Pages

1. Upload everything in this folder to the root of your repository.
2. In the repository, go to Settings → Pages, choose "Deploy from a branch", pick your main branch and the `/ (root)` folder, and save.
3. After a minute the game is live at `https://<your-username>.github.io/<repo-name>/`.

On a phone, open that address and use "Add to Home Screen" to install it as an app. It works offline after the first visit.

## Updating

When you upload a new `index.html`, change `VERSION` at the top of `sw.js` (for example `simply-poker-v2`) so installed copies pick up the update.
