# Deploying to crossed-wires.croftware.com

The site is plain static files, served by GitHub Pages with the Croftware subdomain. It follows the same setup as portknockie.croftware.com.

## 1. Create the repository

```bash
cd crossed-wires          # the unzipped folder
git init -b main
git add .
git commit -m "Crossed Wires: first release"
gh repo create crossed-wires --public --source=. --push
# or create an empty repo named crossed-wires on github.com, then:
# git remote add origin git@github.com:<your-username>/crossed-wires.git
# git push -u origin main
```

GitHub Pages is free for public repositories. A private repository needs GitHub Pro.

## 2. Turn on GitHub Pages

In the repository, open **Settings → Pages**.

- **Source:** Deploy from a branch
- **Branch:** `main`, folder `/ (root)`, then **Save**
- **Custom domain:** this is filled in automatically from the `CNAME` file (`crossed-wires.croftware.com`). If not, type it in and save.

## 3. Add the DNS record at GoDaddy

In GoDaddy, go to **croftware.com → DNS → Add new record**:

| Type  | Name            | Value                      | TTL    |
|-------|-----------------|----------------------------|--------|
| CNAME | `crossed-wires` | `<your-username>.github.io` | 1 hour |

Use exactly the same value as the existing `portknockie` CNAME record: your GitHub username followed by `.github.io`, with no repository name.

## 4. Turn on HTTPS

DNS usually takes a few minutes, sometimes up to an hour. Once **Settings → Pages** shows the domain check as successful, tick **Enforce HTTPS**. The certificate can take up to 15 minutes to be issued.

If you verified croftware.com under **GitHub → Settings → Pages → Verified domains** for Portknockie, the new subdomain is already covered.

## 5. Check it

- https://crossed-wires.croftware.com loads and plays
- Sharing the link in Slack, LinkedIn or iMessage shows the preview card (`og-image.png`). LinkedIn caches previews; use its Post Inspector to refresh.
- On a phone, **Add to Home Screen** installs it with the Crossed Wires icon, and it opens full screen

## Updating later

1. Edit `index.html`
2. In `sw.js`, change `VERSION` (for example `cw-2026-12-01-1`) so returning players get the new version
3. Commit and push. Pages redeploys in about a minute.

## What's in the folder

| File | Purpose |
|------|---------|
| `index.html` | The whole game |
| `CNAME` | Tells GitHub Pages to use crossed-wires.croftware.com |
| `.nojekyll` | Serves files as they are, with no Jekyll processing |
| `manifest.webmanifest` | Makes the game installable on phones (name, colours, icons, screenshots) |
| `sw.js` | Offline cache |
| `icons/` | Favicon (SVG and 32 px), Apple touch icon (180 px), app icons (192 and 512 px, plus a maskable version for Android) |
| `og-image.png` | 1200×630 preview image for social links |
| `screenshots/` | Phone screenshots for the README and install prompts |
| `fonts/` | Self-hosted Fredoka and Nunito, with their OFL licences |
| `404.html` | Sends lost visitors back to the game |
| `robots.txt`, `sitemap.xml` | Search engine basics |
| `LICENSE` | Croftware copyright, free to play |
