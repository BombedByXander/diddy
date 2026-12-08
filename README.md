# Face Storm

A single-page site: 400 copies of one face rain, bounce, float, zoom and sweep across the screen over a giant face that slides left and right forever.

Everything lives in `index.html` (the image is embedded), so there is no build step.

## Deploy on Cloudflare Pages

1. Cloudflare dashboard > Workers & Pages > Create > Pages > Connect to Git.
2. Pick this repo and the `main` branch.
3. Framework preset: **None**. Build command: leave empty. Build output directory: `/` (or leave blank).
4. Save and Deploy.
