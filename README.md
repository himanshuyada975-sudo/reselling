# KartVeda — Multi-Vendor E-Commerce Marketplace

Original full-stack multi-vendor marketplace inspired by Amazon India and Flipkart, built with **React + Vite + Tailwind CSS + Node.js + Express + MongoDB + Mongoose + JWT**.

> **Payment Policy:** Per project requirement, checkout operates **exclusively via Cash on Delivery (COD)**. Online payments (e.g. Razorpay) are disabled on both frontend and backend. Environment placeholders are kept in `server/.env.example` for future opt-in only.

## Architecture Overview

```
d:\Mess\
├── client/          # React 18 + Vite + Tailwind CSS + Recharts
│   └── src/
│       ├── api/         # Axios instance + JWT interceptor + media URL resolver
│       ├── context/     # AuthContext, CartContext, WishlistContext, LocationContext
│       ├── components/  # Reusable UI, Header, Footer, DashboardLayout, ProductCard, Home sections
│       └── pages/       # Storefront, Auth, Seller Dashboard, Super Admin Dashboard
└── server/          # Node.js + Express + MongoDB + Mongoose
    ├── config/      # db.js (MongoDB + optional in-memory dev mode), cloudinary.js (with local fallback)
    ├── models/      # User, Category, Product, Review, Cart, Order, SubOrder, LedgerEntry, Payout, Coupon, Banner, PlatformSettings
    ├── services/    # commissionService, orderService, paymentService (COD-only)
    ├── controllers/ # Auth, Product, Category, Review, Cart, Wishlist, Address, Order, Seller, Admin, Payout, Coupon, Banner, Upload
    ├── middleware/  # auth (JWT/RBAC/approved-seller), errorHandler, rateLimiter, upload (multer validation)
    ├── routes/      # REST API routers under /api/*
    ├── scripts/     # seedData.js & seed.js
    └── tests/       # run-all.js (automated E2E & security audit suite)
```

## Quick Start

### 1. Start Backend API
```bash
npm run server
```
Runs at `http://localhost:5000`.
- When `USE_IN_MEMORY_DB=true` (default in dev `.env`), it spins up a local in-memory MongoDB instance and **automatically seeds realistic data** (Super Admin, 3 approved sellers, 1 pending seller, customers, 8 categories, 14 products, reviews, banners, coupons, orders, ledger entries, and payouts).
- To connect to real MongoDB / Atlas, set `USE_IN_MEMORY_DB=false` and update `MONGO_URI` in `server/.env`, then run `npm run seed`.

### 2. Start Frontend App
```bash
npm run client
```
Runs at `http://localhost:5173`.

### 3. Production Build & Automated Audit
```bash
npm run build
npm run test:audit
```

## Seeded Dev Accounts

| Role | Email | Password |
|------|-------|----------|
| Super Admin | `admin@kartveda.in` | `Admin@KartVeda2026` |
| Approved Seller (Tech) | `techhub@kartveda.in` | `Password@123` |
| Approved Seller (Fashion) | `kalamkari@kartveda.in` | `Password@123` |
| Approved Seller (Home) | `artisanhome@kartveda.in` | `Password@123` |
| Pending Seller | `pending@kartveda.in` | `Password@123` |
| Customer | `customer@kartveda.in` | `Password@123` |
