# MkShop Web

Storefront and admin panel for **MkShop**, a full-stack e-commerce app. Shoppers can browse, search, sign in with Google or GitHub, and pay with Stripe. Admins manage products, orders, customers and coupons from a dashboard with charts.

- **Live demo:** https://mk-shop-mern-frontend.vercel.app
- **Backend repo:** [mkshop-api](https://github.com/Mayank-SDE/mkshop-api)

## Features

**Store**
- Home page with latest products, product detail pages, search with category and brand filters
- Cart saved across visits (redux-persist), coupon discounts, Stripe checkout
- Email and password sign-in plus Google and GitHub OAuth, profile page, order history

**Admin**
- Dashboard with revenue and order stats, bar, pie and line charts (Chart.js)
- Product management with image upload, order processing, customers list, coupon management
- Loading skeletons and toast notifications throughout

## Tech stack

React 18, TypeScript, Vite, Redux Toolkit with RTK Query, redux-persist, React Router 6, Tailwind CSS, Stripe Elements, Chart.js, react-table

## Run it locally

```bash
git clone https://github.com/Mayank-SDE/mkshop-web.git
cd mkshop-web
npm install
echo "VITE_MKSHOP_SERVER=http://localhost:3000" > .env   # URL of mkshop-api
npm run dev
```

## Project structure

```
src/
  pages/          store pages and admin/ (dashboard, charts, management)
  components/     shared UI, admin widgets, loading skeletons
  redux/api/      RTK Query services: product, order, user, coupon, dashboard
  redux/reducer/  cart and user slices
  utils/config.ts API base URL
```
