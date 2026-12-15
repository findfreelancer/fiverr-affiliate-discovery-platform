# FindFreelancer — Fiverr Affiliate Discovery Platform

A premium, mobile-first **affiliate discovery platform** for freelance services. Visitors discover services, search and filter them, compare listings, and click through to the original gig pages on Fiverr through configurable affiliate links.

This is an **independent affiliate discovery platform**. It is not a marketplace: there is no hiring, ordering, messaging, or payment on this site. Every "View on Fiverr" button sends the visitor to Fiverr.

> **Demo status:** This build ships with a clearly labeled **demo catalog** (24 sample listings). Sample sellers, ratings, reviews, and prices are illustrative placeholders — they are **not** verified Fiverr data. Demo affiliate buttons point to `https://www.fiverr.com/` until real per-gig affiliate URLs are configured (see below).

## Run locally

The site is a static single-page app (`index.html`, with CSS and JavaScript included). No build step and no server are required:

1. Open `index.html` in any modern browser, **or**
2. Serve the folder with any static host (Vercel, Netlify, GitHub Pages, nginx, etc.).

## Change the brand

The brand is **FindFreelancer** (domain: findfreelancer.com — to be purchased and pointed at this site; the hello@findfreelancer.com mailbox is created after the domain purchase).

- Fastest: open the site, go to **Admin Dashboard → Settings**, set the brand name, contact email, and social links, and save. The name updates across the site immediately.
- In code: the default brand lives in the `CONFIG` object in the script (`brandName`, `contactEmail`, social URLs, canonical base). Change it there for a permanent default.

## Brand colors

The palette is defined once as CSS variables at the top of the stylesheet:

| Token | Value | Use |
|---|---|---|
| Midnight Indigo | `#22244F` | Brand identity, headings, navigation, footer |
| Electric Violet | `#7657F6` | Primary buttons, links, interactive accents |
| Fresh Mint | `#35D6B0` | Highlights, success indicators |
| Deep Ink | `#111827` | Body text |
| Cloud White | `#F6F7FC` | Page background |
| Soft Border | `#E6E8F0` | Cards, dividers, input outlines |
| Secondary Text | `#667085` | Muted text |
| Primary Hover | `#6242E8` | Button hover |
| Light Violet | `#F0EDFF` | Violet-tinted surfaces |
| Mint Background | `#E7FBF5` | Mint-tinted surfaces |
| Success / Warning / Error | `#159B72` / `#D98A24` / `#D94B55` | Status colors |

Change a variable in one place and the whole site follows.

## Manage listings (Admin Dashboard)

Open **Admin** from the site navigation. The demo admin includes:

- **Overview** — catalog counts and recent activity
- **Manage Services** — search, edit, delete (with confirmation) listings
- **Add New Service** — title, category, seller, starting price, rating, reviews, keywords, description, image upload with preview, featured/trending flags, and the affiliate URL
- **Categories** — add, rename, and remove categories
- **Featured / Trending** — control which listings appear in those homepage sections
- **Click Analytics** — demo click counters per listing (listing ID, title, timestamp)
- **Settings** — brand name, contact email, social links, canonical base, demo-data reset/export

### Configure affiliate URLs

Each listing has an **Affiliate URL** field. Paste the approved Fiverr affiliate link for that gig (from your Fiverr Affiliates dashboard). The site validates that the URL is a real `http(s)` link:

- Valid URL → the "View on Fiverr" button opens it in a new tab with `rel="noopener noreferrer sponsored"`.
- Empty or invalid URL → the button is disabled with a clear "affiliate link not configured" message. The site never invents a link.

Replace every demo placeholder (`https://www.fiverr.com/`) with the real per-gig affiliate URL before launch, and only then remove the demo labeling.

### Demo data and reset

Demo changes are stored in the browser's `localStorage` (key `findfreelancer_demo_v1`) so add/edit/delete survives reloads on the same device. **Settings → Reset demo data** restores the original 24-listing demo catalog. Export is available from Settings as well.

> ⚠️ **Security note:** `localStorage` and the frontend-only admin are **not production-secure**. Anyone with browser access can view or change demo data. Do not ship the demo admin as a production admin — see the backend requirements below.

## What visitors can do

- **Homepage** — hero search, popular searches (each runs a real search), 12 category cards with live counts, Featured, Trending, and Recently Added sections
- **Explore** — combined search + category, price range, rating, featured, trending filters; sorting by newest, price, rating, popularity; live results count and a clear empty state
- **Service details** — breadcrumb, preview gallery, description, seller, rating, price, keywords, related services, affiliate disclosure, and the "View on Fiverr" button
- **Compare** — add up to 3 services and compare them side by side
- **Favorites** — save services for later (browser-local in the demo)
- **Blog / Guides, About, Contact, Privacy, Terms, Affiliate Disclosure** — full content pages; the contact form validates input (real delivery needs the backend mail service below)

Search is case-insensitive and matches title, keywords, category, seller, and description.

## Backend requirements for production

The frontend is production-shaped, but a real launch needs a backend. Required pieces:

1. **Secure admin authentication + roles (RBAC)** — server-side login, hashed passwords, session management, role-based permissions. Replaces the demo frontend admin.
2. **Database** — listings, categories, sellers, clicks, and settings in a real database (e.g., PostgreSQL/Supabase), with the frontend reading published data from an API.
3. **Cloud image storage** — listing images in object storage (e.g., Supabase Storage / S3 / Cloudinary) with resizing and CDN delivery; the database stores URLs only.
4. **Server-side click tracking & analytics** — record affiliate clicks server-side (listing ID, timestamp, referrer) for trustworthy reporting; the demo counters are local-only and are not verified conversions.
5. **Contact mail service** — a transactional email provider (e.g., Resend, SES, SendGrid) so contact-form submissions are actually delivered, with spam protection.
6. **SEO production setup** — server-rendered or pre-rendered meta tags, Open Graph images, canonical URLs on the real domain, `sitemap.xml`, and `robots.txt`.
7. **Fiverr data source** — real listings must come from official Fiverr affiliate feeds/APIs or manually curated approved gigs. **Do not scrape Fiverr**; unauthorized scraping violates Fiverr's terms.
8. **Legal/compliance** — final brand name and logo, real contact details, privacy/terms review, and affiliate disclosure on every affiliate surface (already present in the UI).

## Production checklist

- [x] Finalize brand name — **FindFreelancer**, set in `CONFIG` and across the site (domain findfreelancer.com purchase pending)
- [ ] Replace all 24 demo listings with real, verified gigs and their approved affiliate URLs
- [ ] Remove demo strip/badges only after the real catalog is verified
- [ ] Stand up the backend above; move admin behind secure authentication
- [ ] Set the canonical domain, sitemap, and Open Graph images
- [ ] Connect analytics and verify click reporting end to end
- [ ] Final QA pass: search, filters, detail pages, affiliate buttons, mobile layouts

## QA

See `QA-REPORT.md` in this repository for the verification results of this build.
