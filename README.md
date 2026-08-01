# Arjit “AJ” Bali — Professional Website, Draft 1

A responsive, static academic/engineering portfolio designed for GitHub Pages. It tells a coherent career story—from early curiosity and cleaner-combustion work to EV infrastructure, motor controls, power electronics, and electric aviation—while remaining easy for recruiters and engineering managers to scan.

## Preview locally

Open `index.html` directly, or run a local server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy with GitHub Pages

### Recommended: personal site repository

1. Create a public GitHub repository named exactly:
   `YOUR_GITHUB_USERNAME.github.io`
2. Upload **the contents of this folder** to the repository root.
3. Commit and push to the `main` branch.
4. In GitHub, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select `main` and `/ (root)`, then save.
7. The site will appear at `https://YOUR_GITHUB_USERNAME.github.io`.

### Project repository

The site also uses relative paths, so it can be hosted from a normal repository such as `aj-website`. In that case the URL will be `https://YOUR_GITHUB_USERNAME.github.io/aj-website/`.

## Structure

```text
index.html                         Main one-page professional site
projects/active-filter.html        Ph.D. active-filter project case study
projects/multilevel-inverter.html  M.S./I-HANPC project case study
projects/motor-controls.html       Non-confidential Rivian case study
projects/clean-combustion.html     Optical-engine and fuel-injection story
assets/css/styles.css              All visual styling and responsive behavior
assets/js/main.js                  Theme, menu, filters, scrolling effects
assets/img/*.svg                   Original technical illustrations
assets/files/*.pdf                 Public résumé and CV downloads
```

## First-draft verification checklist

Before making the site public, verify or update:

- Exact author list and final DOI/link for the COMPEL 2026 paper.
- Whether “Best Poster Award” is the exact official award wording.
- The active-filter prototype values and any quantitative results you want public.
- Whether all three patent-pending descriptions can be published at this level.
- Whether the `$50 per vehicle` and `30% turnaround reduction` figures are approved for public use.
- Whether to list the ChargeZone fundraising amount publicly.
- Whether to keep the GPA values on a public website.
- Whether to add a personal phone number. This draft intentionally does **not** publish it.

## High-value additions for Draft 2

1. A professional headshot and one candid lab photo.
2. Photos of the seven-level inverter, active-filter setup, PCB revisions, and test bench.
3. The COMPEL 2026 poster PDF and conference photograph/award photograph.
4. A short 60–90 second research overview video.
5. A custom domain, such as `ajbali.com`, `arjitbali.com`, or `arjitbali.engineer`.
6. A lightweight analytics option, only if desired.

## Adding the COMPEL poster

Place the poster at:

```text
assets/files/arjit-bali-compel-2026-poster.pdf
```

Then add a link in the COMPEL publication entry in `index.html` and the button row in `projects/active-filter.html`.

## Replacing the AJ monogram with a headshot

Add an optimized WebP image at:

```text
assets/img/arjit-bali-headshot.webp
```

Then replace the `.monogram` element in the hero section of `index.html` with:

```html
<img class="headshot" src="assets/img/arjit-bali-headshot.webp" alt="Arjit AJ Bali">
```

Add corresponding `.headshot` styling in `assets/css/styles.css` using the same circular dimensions as `.monogram`.

## Privacy

The website intentionally excludes recommendation letters, recommender contact information, personal home addresses, immigration information, and private details. Résumé/CV PDFs should also be reviewed before publishing.
