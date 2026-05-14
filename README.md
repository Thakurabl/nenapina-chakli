# Nenapina Chakli — design prototype

ನೆನಪಿನ ಚಕ್ಕುಲಿ — "the chakli of memories." A premium D2C chakli brand rooted in Udupi grandmother nostalgia, launching in Karnataka.

This folder is a static HTML/CSS prototype of the website. It is **not the production site** — it exists so we can see and click through the design before rebuilding in Framer + Shopify Buy Button.

## How to view locally

The site uses an external SVG sprite, which means `file://` won't load all icons (browser security blocks cross-file SVG `<use>`). Run a local server:

```powershell
cd "d:\Maxwize-ride the wave\nenapina-chakli"
python -m http.server 8080
# then visit http://localhost:8080
```

## Deploy to Vercel

Two paths — both straightforward, no build step required.

### Path A — Vercel CLI (quickest)

```powershell
# install once
npm i -g vercel

# deploy
cd "d:\Maxwize-ride the wave\nenapina-chakli"
vercel
```

Follow the prompts; pick "no" when asked about a framework (it's a static site). First deploy creates the project; subsequent `vercel --prod` pushes to production.

### Path B — Vercel dashboard (GitHub integration)

1. Push this repo to GitHub.
2. Go to [vercel.com/new](https://vercel.com/new), import the repo.
3. **Set Root Directory** to `nenapina-chakli` (important — the repo has multiple sub-projects).
4. Framework Preset: **Other** (static).
5. Build Command: leave empty.
6. Output Directory: leave empty (Vercel will serve from the root directory).
7. Deploy.

`vercel.json` in this folder handles clean URLs (`/shop` instead of `/shop.html`), cache headers for assets, and basic security headers.

### Custom domain

After first deploy:
1. Vercel → Project → Settings → Domains
2. Add your domain (e.g., `nenapina.in`)
3. Update DNS at your registrar per Vercel's instructions (typically A record or CNAME)

## Locked decisions

| Decision | Value |
|---|---|
| Brand name | Nenapina Chakli (ನೆನಪಿನ ಚಕ್ಕುಲಿ) |
| Positioning | Premium D2C, Karnataka-first, Udupi cultural roots |
| Day-one SKUs | Classic, Butter, Ragi, Methi + Ajji's Box (variety bundle) |
| Production stack | Framer (frontend) + Shopify Buy Button (commerce, when ready) |
| Prototype stack | Static HTML + CSS + external SVG sprite |
| Hosting (prototype) | Vercel |

## Pages

| Page | File | URL (clean) |
|---|---|---|
| Home | `index.html` | `/` |
| Shop | `shop.html` | `/shop` |
| Product detail | `product.html` | `/product` |
| Our Story | `story.html` | `/story` |
| Journal index | `journal.html` | `/journal` |
| Journal post | `journal-post.html` | `/journal-post` |
| Gifting | `gifting.html` | `/gifting` |
| FAQ & Shipping | `faq.html` | `/faq` |
| Contact | `contact.html` | `/contact` |

## Design system

**Palette** — warm, restrained, no pure white anywhere.

| Token | Hex | Use |
|---|---|---|
| `--ivory` | `#F5EDDD` | Primary background |
| `--sandalwood` | `#C9A876` | Secondary surfaces |
| `--terracotta` | `#A0432A` | Brand mark, primary CTA |
| `--coconut-green` | `#3D5A3D` | Navigation, accents |
| `--ink` | `#1A1310` | Body type (warm-shifted black) |
| `--brass` | `#B8893A` | Hover states, chakli mark |

**Typography**
- Display: *Cormorant Garamond* (Google Fonts) — editorial serif
- Body: *Inter*
- Kannada: *Noto Serif Kannada* — equal pitch with English in the brand mark

**The chakli as design language** — the spiral is in the logo, cart, section dividers, and corner-curl on product card hover.

**Udupi motif vocabulary** — tulasi katte, kalasha, banana leaf edge, stone grinder, bharani jar, lotus, Yakshagana mask, brass dabba. One per page, max ~40% opacity.

## Nenapu — journal content pillars

1. **Bele Kathe** — stories of dals (chana, urad, moong, toor)
2. **Hulisu** — fermentation and resting techniques
3. **Bharani** — preservation traditions
4. **Nenapu** — first-person grandmother memories
5. **Habba** — festival cycle (Janmashtami, Deepavali, Sankranti, Yugadi)

## Photography brief (for the real shoot)

Every photography slot in this prototype is a warm-gradient placeholder with a caption describing the brief. Hand off the prototype to your photographer — every "[Photo:]" annotation is a shot list.

Direction: north-facing afternoon window light, hands always visible, brass plates / banana leaves / weathered teak surfaces, never glossy commercial styling. Reference mood: Saveur magazine meets Kinfolk meets a Tamil Brahmin wedding album.

## When you're ready for the Framer build

This prototype's CSS variables, type scale, and component patterns translate directly to Framer style tokens. Rebuild visually in Framer, then drop in Shopify Buy Button embeds on product / cart blocks.

Keep this prototype live on Vercel as a reference URL until the Framer build is at parity.
