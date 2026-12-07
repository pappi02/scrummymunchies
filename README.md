# Scrummy Munchies – Food Brand Website

**Live demo:** [scrummymunchies-delta.vercel.app](https://scrummymunchies-delta.vercel.app)

Front end for a Nairobi food brand: a fast, mobile-first menu site where customers browse dishes, open product pages and build an order in the cart.

## Features
- **Menu** driven by a JSON data file, so items and prices can change without touching components
- **Product pages** generated per item (`/product/[id]`)
- **Cart** with shared state (React Context): add, remove and update quantities
- **Contact form**, loading states, scroll-to-top and optimised images (sharp)
- Fully responsive layout

## Tech stack
Next.js (App Router) · React · TypeScript · CSS · Vercel

## Getting started
```bash
git clone https://github.com/pappi02/scrummymunchies.git
cd scrummymunchies
npm install
npm run dev
```
Open http://localhost:3000.

## Roadmap
`IMPLEMENTATION.md` sets out the next phases: online ordering with M-Pesa/Paystack payments, a Postgres back end, WhatsApp order notifications and an admin dashboard.

## Author
**David Baraka Nyongesa** · [Portfolio](https://david-baraka.vercel.app) · daveeybaraka@gmail.com
