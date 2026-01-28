# Creator Shop (static storefront for digital products)

This is a **static** website you can host for free on **GitHub Pages**.  
It’s designed to sell digital products using **Stripe Payment Links** (works great with static sites).

> Important reality check: GitHub Pages cannot run server code, so you **can’t** securely create Stripe Checkout Sessions or handle Stripe webhooks *on GitHub Pages alone*.  
> With a static site, the best Stripe option is **Payment Links**.

## 1) Set up Stripe Payment Links
In your Stripe Dashboard:
1. Go to **Payment Links** → **Create payment link**
2. Add a **Product** + **Price**
3. In the payment link settings:
   - **After payment** → Redirect to: `https://YOUR_GITHUB_USERNAME.github.io/YOUR_REPO/success.html`
     (or your custom domain URL if you add one later)
   - Enable **Collect customer email** (recommended)
4. Copy the Payment Link URL (looks like `https://buy.stripe.com/...`)

## 2) Add your products (edit `products.json`)
Open `products.json` and replace each product’s `buyUrl` with your Stripe Payment Link.

Example:
- `"buyUrl": "https://buy.stripe.com/abc123..."`

## 3) Publish on GitHub Pages (free)
1. Create a GitHub repo (public is easiest for Pages).
2. Upload all files from this folder to the repo root.
3. In GitHub: **Settings → Pages**
4. Source: **Deploy from a branch**
5. Branch: `main` (root)
6. Your site will be at:
   `https://YOUR_GITHUB_USERNAME.github.io/YOUR_REPO/`

## Digital delivery (with Stripe + static hosting)
Stripe Payment Links take payment, but **Stripe does not automatically deliver files** by itself.

You have 3 practical options:

### Option A — Manual delivery (free, simplest)
- After purchase, Stripe emails you the order.
- You email the download link/file to the customer.

### Option B — Automated delivery using an automation tool (usually free tier)
Use **Zapier** or **Make**:
- Trigger: *Stripe payment succeeded*
- Action: *Send email with your download link* (Gmail/Email app)

This is the quickest “no-code” path, but the free tier limits vary by provider.

### Option C — Keep GitHub Pages for the site, add a tiny backend for secure downloads (best UX)
Host the storefront on GitHub Pages, and use a free-tier backend like:
- **Cloudflare Workers** (webhooks + token links), or
- **Netlify Functions** (requires Netlify hosting), or
- **Supabase** (DB/storage + edge functions)

This enables the “real” flow: pay → webhook → email → expiring download link.

## Customization quick wins
- Search the HTML files for `Creator Shop` and replace with your brand name.
- Replace images in `/assets` (and update `cover` paths in `products.json`).
- Update legal pages (`terms.html`, `privacy.html`, `refunds.html`) for your business.

## Contact form
Currently uses `mailto:`.  
If you want form submissions without backend, use:
- Formspree (free tier)
- Getform (free tier)


## 2) Manual delivery with Google Drive (recommended for PDFs/PNGs/audio)

Stripe Payment Links handle the payment. You deliver files manually by sending a Google Drive link.

### A simple, low-drama workflow
1. Create a folder in Drive: `Digital Products / Deliveries`
2. Upload each product as a single file **or ZIP** (PNG packs should be ZIP; audio packs usually ZIP).
3. When a sale comes in (Stripe → Payments), copy the customer email and the item name.
4. In Google Drive, **make a fresh copy** of the product file/ZIP into a new folder named like:
   `2026-01-28_customer@email.com_product-name`
5. Right‑click the file → **Get link** → set to **Anyone with the link** → **Viewer**
6. Email the customer the link.

Why the “fresh copy” step? If a link gets shared, you can delete/replace that one copy without breaking access for everyone else.

### Attachment vs link rules of thumb
- PDFs: attach if under ~10–15MB; otherwise send a Drive link.
- PNG packs: ZIP + send a Drive link.
- Audio: almost always send a Drive link (email attachment limits are usually ~20–25MB).

### Stripe settings you should enable
- Payment Link: **Collect customer email**
- Payment Link: **After payment → Redirect** to your `success.html`
- Stripe **Notifications**: enable email alerts for *Successful payments* so you never miss an order.

### Email template (copy/paste)
Subject: Your download — {{Product Name}}

Hi {{Name if available}},

Thanks for your purchase of **{{Product Name}}** 🎉  
Here’s your Google Drive download link: {{LINK}}

If anything doesn’t open or you need it resent, just reply to this email.

— Gary

### MP3 delivery tips
- Prefer one ZIP per product (especially for packs) so customers download once.
- Export at 320kbps; name files clearly.
