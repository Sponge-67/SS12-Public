# SS12: Shift Duel — public website

Static GitHub Pages website for Filament Fly; Android package `com.ss12.shiftduel`, version 0.32.0-shift-duel / 281. No game source, backend, build, signing key, tracking scripts or downloadable game assets are included (only selected screenshots and branding). The public files do not grant a blanket license over the game or third-party material.

## Deploy

1. Verify the developer contact `filamentfly@gmail.com`, ownership of screenshots/branding and the policy text against the exact signed release. See RELEASE-CHECKLIST.md.
2. Create a public repository named `SS12-Public` under `Sponge-67` at https://github.com/new. Description: `Official website, privacy policy, support and credits for SS12: Shift Duel.` For command-line upload, leave README, .gitignore and license initialization unchecked; files are already included.
3. Extract the ZIP and upload its CONTENTS directly to the repository root on `main`. Do not upload the ZIP itself or place `index.html` inside an extra directory. Include the `assets/` and `notices/` directories and hidden `.nojekyll` file. If the web file upload omits `.nojekyll`, create it using Add file → Create new file. It can be empty.
4. Commit the files. Go to Settings → Pages → Build and deployment. Choose Source: Deploy from a branch, Branch: main, Folder: / (root); Save. No Actions workflow, custom domain or server is required. Keep HTTPS enabled.
5. Confirm Pages deployment succeeded and open all URLs in a private browser window. Update the Play Console only after the URLs are live.

| Use | Expected URL |
| --- | --- |
| Website | https://sponge-67.github.io/SS12-Public/ |
| Privacy policy | https://sponge-67.github.io/SS12-Public/privacy.html |
| Support | https://sponge-67.github.io/SS12-Public/support.html |
| Credits | https://sponge-67.github.io/SS12-Public/credits.html |

These URLs are proposed, not verified live. If using a different owner/repo, update the URLs and the base in 404.html. The normal pages use relative links and also work locally.

## Linux Git upload (empty new repository)

From the extracted folder containing index.html:

```sh
git init -b main
git add .
git commit -m "Publish SS12 closed-test website"
git remote add origin https://github.com/Sponge-67/SS12-Public.git
git push -u origin main
```

Use your configured GitHub credentials; do not put tokens in files or commands shared publicly. If the repository already exists with commits, clone it first and copy the site files into the clone, then commit and push. Do not force-push.

Local preview: `python3 -m http.server 8080` from this directory; open `http://localhost:8080/`.

Official instructions: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
