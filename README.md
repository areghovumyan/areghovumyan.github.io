# Rousing Gaming website

The public website of Rousing Gaming: https://areghovumyan.github.io/

Plain HTML and CSS. No build step, dependencies, analytics or ads. This repository holds only the website; game source code is kept elsewhere.

## Structure

| File | Purpose |
| --- | --- |
| `index.html` | Homepage: studio, Soap Cutter, contact |
| `privacy-policy.html` | Soap Cutter privacy policy |
| `support.html` | Support, bug reports, privacy and deletion requests |
| `app-ads.txt` | Authorized ad sellers (plain text, must stay at the root) |
| `404.html` | Not-found page |
| `styles.css` | All styling |
| `assets/` | Icon, logo and screenshots |
| `.nojekyll` | Makes GitHub Pages serve the files as they are |

## Deployment

GitHub Pages publishes the root of the `main` branch. To change the site, edit, preview, commit and push:

```sh
python3 -m http.server 8000   # preview at http://localhost:8000
git add -A && git commit -m "Describe the change" && git push
```

The live site updates within a few minutes. Settings are under **Settings → Pages** in the repository.

## Updating the privacy policy

Edit `privacy-policy.html` and change both dates at the top. Keep the file name, because AdMob and the App Store link to it. Review the policy whenever the game adds or removes an SDK, adds in-app purchases, accounts, analytics or notifications, or settles its audience classification.

## Updating app-ads.txt

One seller per line: `domain, account ID, DIRECT|RESELLER, certification ID`. Paste only lines copied from your own dashboards:

- **Google AdMob:** Apps → app-ads.txt → How to set up app-ads.txt.
- **Unity Ads:** Unity dashboard → Setup → Organization Settings. Set **Developer Website** to `https://areghovumyan.github.io`, then App-ads.txt → Show full list → copy.
- **Pangle:** your account's app-ads.txt lines in the Pangle platform; see https://www.pangleglobal.com/integration/app-ads-txt

Keep the `OWNERDOMAIN` line once, and remove duplicate lines. Check the result at https://areghovumyan.github.io/app-ads.txt

## Adding another game

1. Add its images to `assets/`.
2. Copy the `soap-cutter` section of `index.html`, give it a new `id`, and add a navigation link.
3. Give it its own privacy policy page (for example `new-game-privacy-policy.html`) and add it to `support.html`.

## Connecting a custom domain later

A domain costs money, so none is set up. If you buy one:

1. Verify it under your GitHub account's **Settings → Pages**.
2. In this repository, **Settings → Pages → Custom domain**, enter it (GitHub adds a `CNAME` file).
3. At the registrar, follow https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site for the DNS records.
4. Enable **Enforce HTTPS**.
5. Update `OWNERDOMAIN` in `app-ads.txt`, and the website and privacy URLs in AdMob, Unity, Pangle and App Store Connect.

## Remaining manual actions

- [ ] Add the Unity Ads and Pangle lines to `app-ads.txt`.
- [ ] Enter the privacy policy URL in AdMob → Privacy & messaging.
- [ ] Use the homepage as the marketing/developer website in App Store Connect, then check app-ads.txt status in AdMob.
- [ ] Finalize the game's audience classification and update section 11 of the privacy policy.
- [ ] Add the App Store link to the homepage after release.
