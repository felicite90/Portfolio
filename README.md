# Bogtueyeri Felicite — Portfolio Website

This folder contains the updated static portfolio website for GitHub Pages.

## Folder structure

```text
Portfolio/
├── index.html
├── styles.css
├── script.js
├── README.md
├── .nojekyll
└── assets/
    ├── favicon.svg
    ├── profile-photo.webp
    ├── projects/
    │   └── marketing-campaign-dashboard.webp
    └── image/
        ├── ecommerce-sales-dashboard.webp
        ├── student-academic-performance.webp
        ├── employee-hr-analytics.webp
        ├── social-media-performance.webp
        ├── global-sales-performance.webp
        └── personal-finance-dashboard.webp
```

## Important image filenames

The HTML already points to these exact paths:

- `assets/projects/marketing-campaign-dashboard.webp`
- `assets/image/ecommerce-sales-dashboard.webp`
- `assets/image/student-academic-performance.webp`
- `assets/image/employee-hr-analytics.webp`
- `assets/image/social-media-performance.webp`
- `assets/image/global-sales-performance.webp`
- `assets/image/personal-finance-dashboard.webp`
- `assets/profile-photo.webp`

Keep filenames, spelling, hyphens and `.webp` extensions exactly as shown. GitHub Pages paths are case-sensitive. If your actual files use different names or extensions, either rename the files or update the corresponding `src` and `href` in `index.html`.

## Add to GitHub

1. Download and extract this ZIP.
2. Copy the contents of this folder into the **root** of your GitHub repository named `Portfolio` (not into an extra nested folder).
3. Keep your real image files in the matching `assets` subfolders. The ZIP includes the folder structure but not your personal photo or dashboard screenshots because they were not attached to this chat.
4. Commit/push the changes to the branch configured for GitHub Pages.

## Screenshot sizing

The project screenshot frames have a consistent height. Images use `object-fit: contain`, so complete dashboard screenshots remain visible without being stretched or cropped. If you prefer edge-to-edge filling, change `contain` to `cover` in `styles.css`; note that this can crop dashboard content.
