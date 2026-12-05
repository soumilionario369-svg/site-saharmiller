# Deployment Guide — Sarah Miller website

Last updated: **2026-12-05**. Production commit at that date: **`3a4084d`**.

## 1. Repository

- GitHub: **https://github.com/soumilionario369-svg/site-saharmiller**
- Branch: **`main`** (the only branch; it is the production branch).
- Local working copy (owner's machine): `F:\PROJETOS CLAUDE\SITE SARAH MILLER`.
- Only the files listed by `git ls-files` are on GitHub. Large or internal material (original images, backups, briefs, legal drafts, the sandbox harness) is local only; see `PROJECT_HANDOFF.md` §8.

## 2. How Netlify deployment works

- Netlify site **`sarahmiller`** is linked to the GitHub repo. **Every push to `main` triggers an automatic production deploy** (about 15–30 seconds). There is no staging site.
- There is **no build command**. Netlify publishes the `public/` folder as is and bundles the function in `netlify/functions/`.
- Custom domain: `yumwithsarah.com` (primary) and `www.yumwithsarah.com` (301 redirect to primary). DNS is **Netlify DNS** (the domain is registered at Hostinger, whose nameservers point to Netlify: do not change them). HTTPS certificates are automatic (Let's Encrypt).
- Netlify serves clean URLs: `/privacy-policy` → `privacy-policy.html`, `/checkout` → `/checkout/` → `checkout/index.html`, `/success` → `success.html`.

### `netlify.toml` (summary)
```toml
[build]
  publish = "public"
  functions = "netlify/functions"
[build.environment]
  NODE_VERSION = "20"
```
Headers:
- All paths: `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `X-Frame-Options: SAMEORIGIN`, `Permissions-Policy: camera=(), microphone=(), geolocation=()`.
- `/*.html` and `/js/site-config.js`: `Cache-Control: public, max-age=0, must-revalidate`.
- `/css/*`, `/js/*`: `max-age=3600, must-revalidate`.
- `/assets/optimized/*`: `max-age=86400, stale-while-revalidate=604800`.
- Nothing is marked immutable (file names are not fingerprinted), so edits reach visitors quickly. If you change an image **without renaming it**, browsers may keep the old one for up to a day; rename the file (e.g. add `-v2`) when that matters.
- Checkout files (`/checkout/*`) use Netlify's default (revalidate on every request).

## 3. Environment variables (Netlify → Project → Environment variables)

Values are **not** stored in the repo. Never commit them or put them under `public/`.

| Variable | Required | Secret | Value / notes |
|---|---|---|---|
| `RESEND_API_KEY` | Yes | **Yes** ("Contains secret values" checked; scopes Builds/Functions/Runtime) | Resend API key, "Sending access" only, restricted to `yumwithsarah.com`. Created in Resend as `site-contato`. |
| `CONTACT_FROM` | Yes | No | Verified sender. Current: `Yum with Sarah <contact@yumwithsarah.com>` (any address on the verified domain works; no mailbox needed). |
| `CONTACT_TO` | No | No | Recipient. Unset → defaults to `millersarahj980@gmail.com` (constant `TO_DEFAULT` in `api/contact.js`). |
| `ALLOWED_ORIGIN` | No | No | Extra allowed Origin for cross-site posts. Unset is fine: same-host posts are always allowed. |

**After adding or changing a variable, trigger a redeploy** (Deploys → Trigger deploy → Deploy project), or it will not take effect.

To rotate the Resend key: create a new key in Resend, update `RESEND_API_KEY` in Netlify, redeploy, send a test message, then delete the old key in Resend.

## 4. Contact form (how it works)

1. `public/contact.html` (generated) contains the form; `public/js/contact.js` validates it and POSTs JSON to `/api/contact` (`CONTACT_ENDPOINT` in `site-config.js`).
2. `netlify/functions/contact.mjs` (Netlify Functions v2, `export const config = { path: '/api/contact' }`) rejects bodies over 12 KB (413) and passes the request to `api/contact.js`.
3. `api/contact.js`: method must be POST (else 405); Origin must match the host (else 403); honeypot field `website` filled → fake 200; rate limit 5 per 10 min per IP (429, in-memory); field validation (422 with per-field errors; limits: name 100, email 254, subject 150, order 60, message 3000); missing `RESEND_API_KEY`/`CONTACT_FROM` → 503 `not_configured`; otherwise sends via `https://api.resend.com/emails` with subject `[Website] <subject>` and **`reply_to` = the customer's e-mail**, so "Reply" in Gmail answers the customer. It reports success only if Resend accepted the message.
4. Resend: domain `yumwithsarah.com` verified (region São Paulo, sa-east-1). DNS records in Netlify DNS: TXT `resend._domainkey` (DKIM), CNAME `rsend` and CNAME `send` (SPF/return path), TXT `_dmarc` = `v=DMARC1; p=none;`. Do not delete them. "Receiving" is disabled in Resend (send-only).
5. Verified on 2026-11-18: a real message arrived in the Gmail inbox (not spam) from `Yum with Sarah <contact@yumwithsarah.com>`.

Safe live check without sending an e-mail: `GET /api/contact` → 405, and `POST /api/contact` with body `{}` → 422 validation.

## 5. Testing locally before deploying

Prerequisites: Node.js 20+.

```bash
npm install
```

```bash
node server.mjs
```

Then open http://localhost:4173. The server serves only `public/` (allow-list: `/`, `/privacy-policy`, `/refund-policy`, `/contact`, `/success`, `/checkout`, `/checkout/*`, `/css/*`, `/js/*`, `/assets/optimized/*`) plus `/api/contact`. Anything else returns 404, matching production.

- **Contact form locally**: without `RESEND_API_KEY`/`CONTACT_FROM` in the shell environment it returns 503 (expected). To send for real, set them only in your local shell for that session; never write them to a tracked file.
- **Checkout locally**: the production Whop form loads on `http://localhost` (Stripe prints a console warning that live payments require HTTPS). **Never pay locally.** Add `?qa=1` to `/checkout` to see a log of the exact Plan IDs sent to Whop.
- **Regenerating pages**: after editing `scripts/build-pages.mjs`, run:

```bash
npm run build:pages
```

and review `git diff public/` (only intended lines should change).

### Minimum local checklist
1. Pages open: `/`, `/checkout`, `/privacy-policy`, `/refund-policy`, `/contact`, `/success`.
2. Landing: the 4 purchase buttons are links to `/checkout`; footer links work; no horizontal scroll at 320, 390, 768 and 1440 px.
3. Checkout: the four combinations show $24.97 / $34.94 / $29.94 / $39.91, add-ons unchecked by default, Whop form loads with no error notice (see `WHOP_CHECKOUT_GUIDE.md` §6).
4. No development text visible (search for "staging", "QA", "TODO", "To be announced", "sandbox").
5. Browser console: no errors from site scripts (Whop's own iframes may log 400/404 for optional payment lookups; that is known and harmless).

## 6. Procedure: change → test → deploy

1. `git pull` (in case GitHub has newer commits) and `git status` (start clean).
2. Make the change (see `PROJECT_HANDOFF.md` §5 for where each kind of content lives).
3. If you edited `scripts/build-pages.mjs`, run `npm run build:pages`.
4. Test locally (§5).
5. Review the full diff: `git diff` and `git status`. Make sure no secrets, no internal notes, no backup or test files are staged, and nothing outside the intended files changed.
6. **Get the owner's explicit approval** to publish (pushing deploys to production immediately).
7. Commit only the intended files and push:

```bash
git add <files>
```

```bash
git commit -m "Short description of the change"
```

```bash
git push origin main
```

8. Wait ~30 s, then verify the live site: the same checks as §5 on https://yumwithsarah.com, plus `/checkout/config.js` still containing the three production Plan IDs and `ENVIRONMENT: "production"`. Compare a changed file with the local copy if needed:

```bash
curl -s "https://yumwithsarah.com/?v=1" | tr -d '\r' | grep -v '/.netlify/scripts/hud' | diff - <(tr -d '\r' < public/index.html)
```

(Netlify's free plan injects one `<script ... /.netlify/scripts/hud ...>` line into each HTML page; ignore it.)

9. Check the commit in Netlify → Deploys (the latest deploy shows `main@<hash>` and "Published").

## 7. Rollback

- Fastest: Netlify → Deploys → open the last good deploy → **Publish deploy**. This restores the previous version instantly. Then use **Lock to stop auto publishing** if you need time, and remember to unlock later.
- In git: `git revert <bad-commit>` then push (creates a new commit that undoes the change). Avoid `git push --force` on `main`.

## 8. Precautions

- Every file under `public/` is public. Never put keys, tokens, internal notes or test routes there.
- Do not change the domain's nameservers at Hostinger, and do not delete the Netlify DNS records for the site or for Resend.
- Do not commit `_backup/`, `checkout-test/`, `assets/original/`, `.env*` files, zips, or the brief/prompt files (most are already in `.gitignore`; `checkout-test/` and the checkout master prompt are untracked, so do not use `git add -A` / `git add .` blindly).
- Changing the Whop payment-method configuration, plans or prices affects production immediately, independent of any deploy (see `WHOP_CHECKOUT_GUIDE.md`).
