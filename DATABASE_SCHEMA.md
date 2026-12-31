# KartVeda Database Schema (MongoDB / Mongoose)

KartVeda uses **MongoDB + Mongoose** with **12 collections** (the NoSQL equivalent of relational tables). All collections and indexes are automatically created and synced by `server/config/db.js` on startup or by running `npm run db:init`.

## Persistent Local Storage vs External MongoDB
- **Local Persistent Mode (Default in `server/.env`)**: `USE_IN_MEMORY_DB=true` + `PERSIST_DEV_DB=true` runs MongoDB's real **WiredTiger** storage engine saved on disk at `server/data/mongodb/`. Every user, customer, seller, product, cart, order, suborder, review, ledger entry, and payout **stays saved permanently across server restarts**, and login sessions do **not** reset!
- **External MongoDB / Atlas Mode**: Set `USE_IN_MEMORY_DB=false` and configure `MONGO_URI` in `server/.env`, then run `npm run db:init`.

---

## Entity Relationships

```
users (customers, sellers, admins)
  ├── addresses[] (embedded delivery addresses)
  ├── wishlist[]  → products._id
  ├── sellerProfile (embedded business info, GSTIN, approvalStatus, commission)
  ├── carts (1:1 per user) → products._id, users._id (seller)
  ├── orders (master order) → users._id (customer)
  │     └── suborders (1 per seller) → orders._id, users._id (seller & customer), products._id
  │           └── ledgerentries (sale, commission, refund_deduction, payout)
  ├── payouts → users._id (seller, processedBy admin)
  └── reviews → products._id, users._id

categories → products.category
coupons    → applied on orders
banners    → storefront hero carousel
platformsettings → singleton global config
```

---

## All 12 Collections (Tables)

| # | Collection | Mongoose Model File | Key Fields |
|---|------------|---------------------|------------|
| 1 | `users` | [User.js](file:///d:/Mess/server/models/User.js) | `fullName`, `email` (unique), `mobile`, `password` (bcrypt hashed), `role` (`customer`/`seller`/`admin`), `isSuspended`, `addresses[]` (fullName, mobile, addressLine1/2, landmark, city, state, pincode, isDefault), `wishlist[]`, `sellerProfile` (businessName, gstin, approvalStatus, customCommissionRate, bankDetails) |
| 2 | `categories` | [Category.js](file:///d:/Mess/server/models/Category.js) | `name` (unique), `slug` (unique), `description`, `image`, `icon`, `commissionRate`, `isActive`, `displayOrder` |
| 3 | `products` | [Product.js](file:///d:/Mess/server/models/Product.js) | `seller` (ref `User`), `category` (ref `Category`), `name`, `slug` (unique), `description`, `brand`, `sku`, `regularPrice`, `discountPrice`, `stock`, `images[]` (`url`, `publicId`, `provider`), `color`, `size`, `variants[]`, `specifications[]`, `status` (`pending`/`active`/`inactive`/`rejected`), `rating`, `numReviews`, `soldCount`, `isTrending`, `isBestSeller`, `isDeal` |
| 4 | `carts` | [Cart.js](file:///d:/Mess/server/models/Cart.js) | `user` (unique ref `User`), `items[]` (`product`, `seller`, `variantId`, `variantName`, `quantity`) |
| 5 | `orders` | [Order.js](file:///d:/Mess/server/models/Order.js) | `orderNumber` (unique), `customer` (ref `User`), `shippingAddress` (fullName, mobile, pincode, addressLine1/2, landmark, city, state), `paymentMethod` (`COD`), `paymentStatus`, `subtotal`, `discount`, `shippingFee`, `tax`, `total`, `coupon`, `status`, `idempotencyKey` (unique sparse), `notes` |
| 6 | `suborders` | [SubOrder.js](file:///d:/Mess/server/models/SubOrder.js) | `masterOrder` (ref `Order`), `subOrderNumber` (unique), `customer`, `seller`, `sellerBusinessName`, `shippingAddress`, `items[]`, `subtotal`, `discountShare`, `shippingFee`, `tax`, `total`, `commissionRate`, `commissionAmount`, `sellerPayable`, `codCollected`, `status`, `statusHistory[]`, `trackingInfo` (`courier`, `trackingNumber`, `estimatedDelivery`), `returnRequest`, `refundStatus`, `settlementRecorded` |
| 7 | `reviews` | [Review.js](file:///d:/Mess/server/models/Review.js) | `product` (ref `Product`), `user` (ref `User`), `rating` (1–5), `title`, `comment`, `isVerifiedPurchase` (unique index: `{ product, user }`) |
| 8 | `ledgerentries` | [LedgerEntry.js](file:///d:/Mess/server/models/LedgerEntry.js) | `seller`, `subOrder`, `payout`, `type` (`sale`/`commission`/`refund_deduction`/`payout`/`adjustment`), `direction` (`credit`/`debit`), `amount`, `status`, `description`, `processedBy` |
| 9 | `payouts` | [Payout.js](file:///d:/Mess/server/models/Payout.js) | `payoutNumber` (unique), `seller`, `amount`, `method`, `status` (`pending`/`approved`/`completed`/`rejected`), `referenceNumber`, `notes`, `adminNotes`, `requestedAt`, `processedAt`, `processedBy` |
| 10 | `coupons` | [Coupon.js](file:///d:/Mess/server/models/Coupon.js) | `code` (unique uppercase), `description`, `discountType` (`percent`/`flat`), `discountValue`, `minOrderValue`, `maxDiscount`, `usageLimit`, `usedCount`, `expiresAt`, `isActive` |
| 11 | `banners` | [Banner.js](file:///d:/Mess/server/models/Banner.js) | `title`, `subtitle`, `badge`, `ctaText`, `ctaLink`, `imageUrl`, `bgGradient`, `displayOrder`, `isActive` |
| 12 | `platformsettings` | [PlatformSettings.js](file:///d:/Mess/server/models/PlatformSettings.js) | `key` (`global`), `storeName`, `globalCommissionRate`, `shippingFeePerSeller`, `freeShippingThreshold`, `taxRate`, `codEnabled` (`true`), `onlinePaymentEnabled` (`false`), `autoApproveProducts` |

## Commands

```bash
# Create all 12 collections, sync indexes, seed sample data (if empty), and print counts
npm run db:init

# Start backend server (auto-creates collections & persists data to server/data/mongodb/)
npm run server

# Run isolated E2E & security audit suite (uses temporary RAM DB, never modifies saved data)
npm run test:audit
```
