# Roadrunner – Private website, public later

Your map is ready to publish as a static website. The files in this folder (`index.html`) are the full Roadrunner app.

## Goal

- **Now:** Only you can open the site.
- **Later:** Remove the lock and anyone can visit.

---

## Recommended: Cloudflare Pages + Cloudflare Access (free for personal use)

Best balance of **free**, **private**, and **easy to go public later**.

### 1. Put the site on Cloudflare Pages

1. Create a [Cloudflare](https://dash.cloudflare.com) account (if needed).
2. Go to **Workers & Pages** → **Create** → **Pages** → **Upload assets**.
3. Upload everything in this `website` folder (at minimum `index.html`).
4. Deploy — you get a URL like `https://roadrunner-xxxx.pages.dev`.

### 2. Lock it so only you can access

1. In Cloudflare dashboard: **Zero Trust** → **Access** → **Applications**.
2. **Add an application** → type **Self-hosted**.
3. Application domain: your Pages URL (e.g. `roadrunner-xxxx.pages.dev`).
4. Policy: **Allow** → include **your email** only (e.g. `you@example.com`).
5. Identity provider: one-time PIN to your email, or Google/Microsoft login.

Result: visitors see a login screen; only your account gets through.

### 3. When you want to make it public

1. Zero Trust → **Access** → your application → **Delete** the application (or disable the policy).
2. The site stays at the same URL — now open to everyone.

Optional: add a custom domain (e.g. `roadrunner.yourdomain.com`) in Pages settings.

---

## Other options

| Option | Private how? | Go public later? |
|--------|----------------|------------------|
| **Netlify** | Password protection (paid plan) or don’t share URL | Remove password |
| **Vercel** | Password protection (Pro plan) | Remove protection |
| **Azure Static Web Apps** | Easy Auth / Entra ID (good if you use Microsoft at work) | Change auth rules |
| **Local only** | Open `index.html` on your PC — never upload | Deploy when ready |

---

## Updating the site (only you)

1. Edit `index.html` locally (or ask Cursor to update it).
2. Re-upload / redeploy to the same host (drag-and-drop on Cloudflare Pages, or connect a private Git repo later).

If you use **Cloudflare Access**, only you can **view** the site; **deploy** access is controlled by your Cloudflare login (keep 2FA enabled).

---

## Do not rely on a “password in the HTML file”

A password typed into the page itself can be bypassed by anyone who views the source. Real privacy needs **server-side or edge login** (Cloudflare Access, hosting password, etc.).

---

## Quick test (private, on your computer)

Double-click `index.html` or open it in a browser. No one else can see it until you deploy to the internet.
