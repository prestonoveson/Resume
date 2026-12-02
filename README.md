# Preston Oveson — Resume & Preconstruction Portfolio

Static single-page resume website built with plain HTML, CSS, and lightweight progressive-enhancement JavaScript for GitHub Pages hosting.

## Overview

- **Focus:** Preconstruction, Concrete Estimating & Civil/Site Development
- **Featured Work:**
  - **Rivian Dealership (Draper, UT):** Sheet `C-1.0` Civil Site Plan drafted at Staten Engineering, PLLC and bid through completion with BH, Inc. (BHI), with an interactive full-sheet lightbox viewer.
  - **Civil 3D Surfaces, Grading & Municipal Utility Sets:** 3D TIN surfaces, alignments, grading plans, and pipe network submittals.
  - **Concrete Quantity Takeoffs & Subcontractor Bid Leveling:** Civil, heavy civil, medical, and commercial concrete scoping and bid leveling.
- **Synchronized PDF Resume:** [Resume.pdf](Resume.pdf)

## Repository Structure

```text
.
├── index.html                          # Single-page semantic HTML resume & lightbox viewer
├── styles.css                          # Responsive layout, typography, and single-accent design tokens
├── Resume.pdf                          # Synchronized downloadable PDF resume
├── [1] C-1.0 SITE-C-1.0 SITE.pdf       # Example Sheet C-1.0 Civil Site Plan (redacted/watermarked)
└── assets/
    ├── project-rivian.webp             # Full Sheet C-1.0 16:9 card thumbnail
    ├── project-rivian-full.webp        # High-resolution Sheet C-1.0 modal plate
    ├── project-grading.webp            # Civil 3D surface & grading workflow schematic
    └── project-takeoff.webp            # Concrete quantity takeoff & bid leveling schematic
```

## Local Preview

Open `index.html` directly in any browser, or serve locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## GitHub Pages Deployment

Enable GitHub Pages in **Settings → Pages** with **Deploy from a branch** set to **`main`** and **`/ (root)`** to publish at:

`https://prestonoveson.github.io/Resume/`
