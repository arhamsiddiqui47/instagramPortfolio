# Arham Siddiqui | Creator Portfolio

A single-page portfolio site for **Arham Siddiqui** ([@arham_siddiqui47](https://www.instagram.com/arham_siddiqui47/)), a Karachi-based reel creator. It presents his audience stats, past brand work, services and rates, and contact options for brand collaborations.

Live site: deployed with GitHub Pages from the `main` branch.

## Features

- **Hero section** with profile photo, handle, bio and an "Open for collaborations" badge
- **Animated stats** (3K+ followers, 45M+ total views, 450+ reels) that count up on load
- **Brands section** with logos and links to each brand's Instagram page
- **Insights** section with audience breakdown (age range, gender, top countries and cities)
- **Services** covering brand integration, UGC creation, appearances, street interviews and reel formats
- **Pricing** cards for a single story, a promotional reel, and a custom package
- **Reels** showcase, testimonials, and a "How it works" process section
- **Contact** block with WhatsApp, Instagram DM, TikTok and email links
- **Responsive layout** with a mobile hamburger menu
- **Scroll reveal** animations, disabled automatically when the visitor prefers reduced motion
- **SEO and social metadata**: title, description, Open Graph and Twitter card tags

## Tech stack

- HTML5
- CSS3 (`Assets/style.css`)
- Vanilla JavaScript (`Assets/script.js`), no frameworks or build step
- [Inter](https://fonts.google.com/specimen/Inter) font from Google Fonts
- [Font Awesome 6.4.0](https://fontawesome.com/) icons from cdnjs

## Project structure

```
.
├── index.html                  # Full page markup and content
├── Assets/
│   ├── style.css               # All styles
│   ├── script.js               # Mobile nav, scroll reveal, stat count-up
│   └── *.jpg / *.png / *.jfif  # Profile photo and brand/event images
└── .github/
    └── workflows/
        └── static.yml          # GitHub Pages deployment workflow
```

## Running locally

No build step is needed. Either open the file directly or serve the folder:

```bash
# Option 1: open index.html in a browser

# Option 2: serve with any static server, for example:
npx serve .
# or
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deployment

The workflow in `.github/workflows/static.yml` deploys the repository to GitHub Pages on every push to `main`. It can also be run manually from the Actions tab (`workflow_dispatch`).

To enable it on a fork:

1. Go to **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Push to `main`.

## Updating content

Most content is plain HTML in `index.html`:

- **Stats:** the `data-count` and `data-suffix` attributes on the `.stat` elements in the hero section
- **Brands:** one card per brand in the Brands section, with the logo image and Instagram link
- **Pricing:** the `.price-card` blocks in the Pricing section
- **Contact links:** the WhatsApp, Instagram, TikTok and email `href` values near the bottom of the page
- **Images:** replace files in `Assets/` and keep the same file names, or update the `src` attributes

Colours, fonts and spacing live in `Assets/style.css`.

## Contact

- Email: [arhamsiddiqui47@gmail.com](mailto:arhamsiddiqui47@gmail.com)
- Instagram: [@arham_siddiqui47](https://www.instagram.com/arham_siddiqui47/)
- TikTok: [@arhamsiddiqui47](https://www.tiktok.com/@arhamsiddiqui47)
