# Paradise Nursery — e-plantShopping

A responsive React houseplant storefront with a landing page, categorized plant catalog, and interactive shopping cart.

## Features
- Three pages: Home, Plants, and Cart
- 18 houseplants in three categories (six plants per category)
- Product images, descriptions, prices, and Add to Cart controls
- Redux Toolkit cart state shared across the application
- Increment, decrement, and delete cart items
- Dynamic navbar cart count and calculated subtotals/totals
- Continue Shopping and Checkout (Coming Soon) actions
- Responsive layout for desktop, tablet, and mobile

## Technology
React, Vite, React Router, Redux Toolkit, React Redux, and CSS.

## Run locally
1. Install Node.js LTS.
2. Open a terminal in this project folder.
3. Run `npm install`.
4. Run `npm run dev` and open the local URL printed by Vite (usually http://localhost:5173).
5. Run `npm run build` to create a production build.

## Publish to GitHub
Create a **public** repository named `e-plantShopping`, then run these commands from this folder (replace YOUR-USERNAME):

```bash
git init
git add .
git commit -m "Build Paradise Nursery shopping application"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/e-plantShopping.git
git push -u origin main
```

## Deploy with GitHub Pages
This project uses HashRouter, so client-side page navigation works on GitHub Pages.

```bash
npm install
npm run deploy
```

In GitHub, open **Settings → Pages** and choose the `gh-pages` branch and `/ (root)` folder if not selected automatically. After publishing, the URL is `https://YOUR-USERNAME.github.io/e-plantShopping/` (replace YOUR-USERNAME). Publishing may take a few minutes.

## Rubric file locations
- `README.md` — project name and setup/deployment instructions
- `src/components/AboutUs.jsx` — company description and landing page
- `src/App.css` — landing background image and application styling
- `src/App.jsx` — application routes
- `src/CartSlice.jsx` — Redux Toolkit cart slice and selectors
- `src/components/ProductList.jsx` — plant categories, product cards, and Add to Cart
- `src/components/CartItem.jsx` — shopping cart, quantities, subtotals, delete, and checkout
- `src/components/PlantHeader.jsx` — shared navigation header
- `src/store.js` — Redux store configuration
