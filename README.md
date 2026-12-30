# Renewable Warriors website

Static site for **renewablewarriors.com**, hosted on GitHub Pages.

- `index.html` — the whole site (HTML, CSS and script in one file)
- `assets/logos/` — logo files (SVG and PNG)
- `CNAME` — tells GitHub Pages to serve the site at renewablewarriors.com

## Updating the site
Edit `index.html`, commit and push to `main`. GitHub Pages redeploys in about a minute.

## Quote form
The form currently prepares an email to quotes@renewablewarriors.com. To receive submissions
directly, create a form at a service such as Formspree and paste its URL into `FORM_ENDPOINT`
near the bottom of `index.html`.

## GoDaddy DNS (one-time)
In GoDaddy → My Products → renewablewarriors.com → DNS, delete any existing A records for `@`
(including GoDaddy "Parked") and any CNAME for `www`, then add:

| Type  | Name | Value                   |
|-------|------|-------------------------|
| A     | @    | 185.199.108.153         |
| A     | @    | 185.199.109.153         |
| A     | @    | 185.199.110.153         |
| A     | @    | 185.199.111.153         |
| CNAME | www  | DevGrumpOps.github.io    |

Then in this repo: Settings → Pages → Custom domain = `renewablewarriors.com`, and tick
**Enforce HTTPS** once the certificate is issued (can take up to an hour or so after DNS updates).
