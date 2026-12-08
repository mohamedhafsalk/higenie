# Hi-Genie: Commercial Cleaning & Hygiene Solutions

Website for **Hi-Genie Sanity Solutions**: specialised hygiene treatment for restaurants, commercial kitchens and commercial spaces in Kerala.

It's a plain static site (HTML, CSS, a little JavaScript). There's no build step and nothing to install.

## Page sections

1. Top bar and header with logo, menu and **Contact Us**
2. Hero: "Hygiene you can see, measure and trust."
3. Why Hi-Genie: standards, measurement, safety
4. "Customers see everything. Except the kitchen."
5. Numbers band: 5 services, 3 categories, 10 protocols, 0–100 score
6. **Our specialities**: Deep Cleaning, ATP Testing, Pressure Washing, Steam Washing, Dishwashing Solutions
7. Three hygiene categories
8. Industries served
9. Our approach: D1–D10 protocols and the 6-step process
10. Hi-Genie Verified: score, grades and benefits
11. About: Kottakkal → Malappuram → Kerala → Beyond
12. Contact details and enquiry form
13. Footer

## Project structure

```
higenie-website/
├── index.html
├── assets/
│   ├── css/styles.css
│   ├── js/main.js
│   └── img/
│       ├── logo-badge.png        (your logo, also used for link previews)
│       ├── favicon.png
│       ├── apple-touch-icon.png
│       └── photos/               (add your photos here, see below)
├── .gitignore
└── README.md
```

## Before you publish

### 1. Contact details
In `index.html`, search for `[` and replace:
- `[PHONE NUMBER]` and every `tel:+910000000000`
- `[EMAIL ADDRESS]` and every `hello@example.com`

In `assets/js/main.js`, set `ENQUIRY_EMAIL` to the address that should receive enquiries.

### 2. Photos
The site has photo slots that show a grey placeholder until you add the image. Save your photos in `assets/img/photos/` with exactly these names:

| File name | Where it shows | Suggested photo |
|---|---|---|
| `hero.jpg` | Top of the page | Team deep cleaning a commercial kitchen |
| `kitchen.jpg` | "Customers see everything" | Behind the scenes in a busy kitchen |
| `deep-cleaning.jpg` | Service card 1 | Degreasing a hood or worktop |
| `atp-testing.jpg` | Service card 2 | ATP swab or meter on a surface |
| `pressure-washing.jpg` | Service card 3 | Pressure washer on a floor or wall |
| `steam-washing.jpg` | Service card 4 | Steam cleaner on equipment |
| `dishwashing.jpg` | Service card 5 | Clean utensils or dish racks |

Landscape JPGs about 1600 px wide work well. Use your own photos, or stock photos you have a licence for.

### 3. Enquiry form
GitHub Pages can't process forms, so the form opens the visitor's email app with the enquiry filled in. To receive enquiries directly, connect a form service (for example Formspree) and set the form's `action`.

## Preview locally

Open `index.html` in a browser, or run:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Push to GitHub

1. Create an empty repository on GitHub (for example `higenie-website`). Don't add a README there.
2. In this folder, run:

```bash
git init
git add .
git commit -m "Hi-Genie website"
git branch -M main
git remote add origin https://github.com/<your-username>/higenie-website.git
git push -u origin main
```

## Publish free with GitHub Pages

1. On GitHub, open the repository → **Settings** → **Pages**.
2. Set **Source** to *Deploy from a branch*, choose **main** and **/ (root)**, then **Save**.
3. After a minute the site is live at `https://<your-username>.github.io/higenie-website/`.

For your own domain (e.g. `higenie.in`), add it under **Settings → Pages → Custom domain** and point your DNS to GitHub Pages.

## Editing

- **Text:** edit `index.html`. Each section is marked with a comment like `<!-- ============ SERVICES ============ -->`.
- **Colours and fonts:** change the variables at the top of `assets/css/styles.css`.
