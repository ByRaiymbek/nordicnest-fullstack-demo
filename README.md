# NordicNest (GitHub Pages Edition)

Smart-home e-commerce and consultation demo customized as a static single-page app for **GitHub Pages** hosting. All state (cart, wishlist, coupons, orders, addresses, and consultations) persists in `localStorage` with hash-based URL routing (`#home`, `#catalog`, `#product/<id>`, etc.).

## Deploy to GitHub Pages

1. Push the contents of this folder to the root of a GitHub repository (e.g., on the `main` branch).
2. In your GitHub repository, open **Settings → Pages**.
3. Under **Build and deployment**, select either:
   - **GitHub Actions** (uses the included `.github/workflows/deploy.yml` automatically on push to `main`), or
   - **Deploy from a branch** → `main` / `/ (root)`.
4. Your site will be live at `https://<your-username>.github.io/<your-repo>/`.

## What Was Customized

- Moved `index.html` and `assets/` to the repository root for zero-build static hosting.
- Removed the Node.js/Express `backend/` dependency (all interactions run client-side with `localStorage`).
- Added hash-based SPA routing (`#screen` / `#product/<id>`) and browser history support.
- Added `.nojekyll`, `404.html`, and `.github/workflows/deploy.yml` for GitHub Pages.
