# destunso.com

One-page site for Destunso (Destunso Labs Private Limited). Plain HTML, no build step, no
outside calls (fonts are self-hosted). Open `index.html` in a browser to preview it.
Contact everywhere: **contact@destunso.com** (Destunso and KrewX).

## Publish on GitHub Pages (same way as krewx.app)

1. Create a GitHub repo (for example `destunso.site`), put this folder's contents at its root, push.
2. Repo Settings → Pages → deploy from the branch root. `CNAME` already says `destunso.com`.
3. Namecheap DNS for destunso.com: A `@` → 185.199.108.153, 185.199.109.153, 185.199.110.153,
   185.199.111.153; CNAME `www` → `abhiniveshgunasekaran.github.io`. Leave the Google Workspace MX records alone.
4. When the certificate is issued, tick "Enforce HTTPS".

## The project form

A 3-step brief: what they need → details (prefilled from a template for that need) → name and e-mail.

- **Sending:** while `FORM_ENDPOINT` in `index.html` is empty, Send opens the visitor's mail app
  with the brief written out to contact@destunso.com. To have the site send the e-mail itself,
  set up the Google Apps Script in `../website-form-mailer/Code.gs` (steps at its top) and paste
  its web app URL into `FORM_ENDPOINT`. Each brief then arrives from "destunso.com" with a
  reference like `DS-261204-1030-AB12`; Reply goes to the visitor.
- **Spam:** a hidden field, a 3-second minimum and at most 30 e-mails an hour.
- **Links that open the form ready-filled:** `https://destunso.com/?need=software#contact`
  (also `invention`, `hardware`, `prototype`, `partnership`, `krewx`). Good for LinkedIn posts
  and e-mail signatures.
- **Drafts:** kept in the visitor's browser only if they accepted the cookie notice.

## Also on the page

Start-up screen (once per visit; skipped with reduced motion, a tap or any key), dark / light
theme, command menu (Ctrl / ⌘ K or `/`), Save contact card (vCard), Share, legal notices
(privacy, cookies, terms & disclaimer, copyright & inventions, KrewX) in a dialog with links like
`#legal-ip`; without JavaScript they show at the end of the page.

## Brand files

The halftone mark (option 46) and the Cursor wordmark (option 15) are made by
`../_src/build-brand.py` (writes the SVGs and fills the `brand:` markers in `index.html`), then
`../_src/render-brand.py` (PNGs: favicon, apple-touch-icon, og-card, LinkedIn images, poster).

## Before going live

- contact@destunso.com must exist (Google Workspace user or group) before the site or the
  mailer is published.
- Footer: add the CIN and registered office address from the certificate of incorporation
  (a comment marks the spot) and check the legal name matches it exactly.
- The legal notices are a plain-English draft: have them reviewed before launch.
