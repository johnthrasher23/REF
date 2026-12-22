# Rogue Elf Faction (joinref.com)

A small satirical static site for the Rogue Elf Faction, AKA the Eveists AKA the December 24th Group. Plain HTML and CSS. No framework, no build step, no JavaScript, no analytics, no cookies, no external requests.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Home: the mark, the motto, the manifesto |
| `history.html` | Our history |
| `enemies.html` | Our opponents (SCSQ, the Boxing Day Rebellion, and the Twelve Dayers) |
| `evidence.html` | The evidence: outbound links to sleep research, NORAD, and Wikipedia on Christmas Eve traditions |
| `join.html` | The pledge. The button is a `<details>` element and sends nothing anywhere |
| `css/style.css` | All styling |
| `logo.svg`, `favicon.svg` | Standalone copies of the mark (the home page also carries it inline) |
| `logos/` | Standalone copies of the three rival marks (the enemies page carries them inline) |
| `robots.txt`, `sitemap.xml` | Tell search engines the site may be crawled and list its five pages |
| `CNAME` | Tells GitHub Pages the custom domain is `joinref.com` |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

To preview locally, open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit `http://localhost:8000`.

## Publishing on GitHub Pages

1. Create an empty repository on GitHub and push this one to it:

   ```sh
   git remote add origin git@github.com:<user>/<repo>.git
   git push -u origin main
   ```

2. In the repository, open Settings, then Pages. Under "Build and deployment," choose "Deploy from a branch," branch `main`, folder `/ (root)`.

3. Under "Custom domain," enter `joinref.com` and save. The `CNAME` file in this repo already holds that value, so GitHub will not need to add one.

## Pointing joinref.com at GitHub Pages (DreamHost DNS)

The domain is registered at DreamHost and uses DreamHost nameservers, so the records are added in the DreamHost panel.

1. In the panel, open Manage Websites. If joinref.com has DreamHost hosting attached, set it to DNS Only first. DreamHost does not allow a root A record pointing elsewhere while the domain is hosted there.

2. Open DNS Settings for joinref.com (the three-dots menu beside the domain), choose Add Record, and add four A records with the Host field left blank:

   ```
   185.199.108.153
   185.199.109.153
   185.199.110.153
   185.199.111.153
   ```

3. Optionally add four AAAA records, Host blank, for IPv6:

   ```
   2606:50c0:8000::153
   2606:50c0:8001::153
   2606:50c0:8002::153
   2606:50c0:8003::153
   ```

4. Add one CNAME record with Host `www` pointing to `<user>.github.io` (the account's Pages domain, without the repository name). GitHub then redirects www.joinref.com to joinref.com.

5. Wait for DNS to propagate, which can take up to a day. Back in Settings, Pages, the domain check should turn green. Then tick "Enforce HTTPS."

To confirm the records from a terminal:

```sh
dig joinref.com +noall +answer -t A
dig www.joinref.com +noall +answer -t CNAME
```

The addresses above come from GitHub's "Managing a custom domain for your GitHub Pages site" documentation, checked on 2026-12-22. If GitHub changes them, that page is the source of record.
