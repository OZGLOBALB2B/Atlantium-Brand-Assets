# Atlantium Brand Guidelines

Static brand guidelines site for Atlantium Technologies, prepared by OZ Global B2B.

Sources: Atlantium Guidelines 2023 (V3), Brand Guidelines & Tone of Voice 2025, the Atlantium Website UI (Figma, 2026) and Atlantium's master logo files.

## Contents

```
index.html            The whole site (HTML, CSS and JS in one file)
assets/img/           Photos and product images
assets/video/         Hero background video
downloads/master/     Original Illustrator master files (RGB and CMYK)
.nojekyll             Tells GitHub Pages to serve files as they are
```

Logo downloads (SVG, PNG, PDF and the ZIP pack) are generated in the browser from the artwork inside `index.html`, so there is no build step.

## Publish on Vercel
1. Upload these files to the **root** of a GitHub repository, so that `index.html` sits at the top level.
2. In Vercel: **Add New → Project**, import the repository.
3. Framework Preset: **Other**. Leave Build Command and Output Directory empty. Root Directory: `./`.
4. Deploy.

## Notes
- Open the site through a web server or the deployed URL, not by double-clicking `index.html`.
- Fonts load from Google Fonts (DM Serif Display, Poppins). Ploni (Hebrew) is a licensed font and is not included.
