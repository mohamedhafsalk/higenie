# Hi-Genie: Commercial Cleaning & Hygiene Solutions

Website for **Hi-Genie Sanity Solutions**: specialised hygiene treatment for restaurants, commercial kitchens and commercial spaces in Kerala.

The whole site is **one file, `index.html`**. The styles, script, logo and all illustrations are built into it, so there are no folders to upload.

## Repository contents

```
index.html   ← the website
README.md    ← this file
```

## Page sections

1. Top bar, header with logo and menu
2. Hero: "Hygiene you can see, measure and trust."
3. Why Hi-Genie: standards, measurement, safety
4. "Customers see everything. Except the kitchen."
5. Numbers band: 5 services, 3 categories, 10 protocols, 0–100 score
6. Our specialities: Deep Cleaning, ATP Testing, Pressure Washing, Steam Washing, Dishwashing Solutions
7. Three hygiene categories
8. Industries served
9. Our approach: D1–D10 protocols and the 6-step process
10. Hi-Genie Verified: score, grades and benefits
11. About: Kottakkal → Malappuram → Kerala → Beyond
12. Contact details and enquiry form
13. Footer

## Before you publish

Open `index.html` in any text editor (or edit it directly on GitHub with the pencil icon) and use Find to replace:

| Find | Replace with |
|---|---|
| `[PHONE NUMBER]` | your phone number, as people should see it |
| `+910000000000` | your phone number for the call link, e.g. `+919876543210` |
| `[EMAIL ADDRESS]` | your email, as people should see it |
| `hello@example.com` | your email (used by the links and the enquiry form) |

The enquiry form opens the visitor's email app with their details filled in.

## Put it on GitHub

1. On GitHub, click **New repository**, name it (e.g. `higenie-website`) and click **Create repository**.
2. Click **uploading an existing file**.
3. Drag in `index.html` and `README.md`, then click **Commit changes**.

## Deploy on Vercel

1. In Vercel, click **Add New → Project** and import the GitHub repository.
2. Leave **Framework Preset** as **Other**, with **Build Command** and **Output Directory** empty, and **Root Directory** as `./`.
3. Click **Deploy**. Your site will be live at `https://<project-name>.vercel.app`.

Every time you change `index.html` on GitHub, Vercel updates the site automatically.

> If you see **404 NOT_FOUND**, `index.html` isn't at the top level of the repository. Make sure it isn't inside a folder.

## Editing

- **Text:** edit `index.html`. Each section starts with a comment like `<!-- ============ SERVICES ============ -->`.
- **Colours:** in the `<style>` section near the top, change the values under `:root` (`--navy`, `--teal`, `--gold`).
