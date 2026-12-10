# DeshiCraft — Tailwind CSS v4 HTML Template (Batch 5)

**Contemporary Bengal Heritage & Artisan Luxury** pure static HTML template kit built with **Tailwind CSS v4** (`@tailwindcss/browser@4` + `@theme` CSS-first tokens), inline SVG icons (zero custom JavaScript), accessible native HTML5 primitives (`<dialog>`, `<search>`, `<fieldset>`, `aria-pressed`), and static sample content synced directly with [`../data/`](../data/).

## Design System Tokens (`@theme`)

Copy the `@theme` block into your Next.js `globals.css` (`@import "tailwindcss";`):

- **Typography:** `Cormorant Garamond` (Editorial Display Serif), `Manrope` (UI & Product Sans), `Noto Serif Bengali` + `Hind Siliguri` (Bangla), `JetBrains Mono` (Prices & Order IDs)
- **Palette:**
  - `--color-ivory: #FAF8F4` (Warm Alabaster Canvas)
  - `--color-linen: #FFFFFF` (Crisp Elevated Surface)
  - `--color-sand: #F3EDE4` / `--color-stone: #E8E0D5` (Warm Neutral & Hairline Borders)
  - `--color-terracotta: #A63D1E` (Deep Bengal Terracotta Vermilion)
  - `--color-forest: #122B23` (Heritage Museum Emerald)
  - `--color-brass: #B88636` (Antique Artisan Brass)

## Included HTML Templates (18 Pages)

| File | Purpose |
|---|---|
| `index.html` | Editorial Home Page (Hero + Search, Shop by Category, Featured/Trending, Artisan Story) |
| `products.html` | Search Results & Multi-Facet Sidebar Filter Catalog (Active keyword UX, Price/Size/Category/Rating, Pagination) |
| `details.html` | Product Details (Interactive Gallery, Stock Lock notice, Social Share, Tabbed Reviews/Description/Shop Info, Native `<dialog>` Review Modal, Related Products) |
| `ReviewModal.html` | Standalone Write a Review Modal Showcase |
| `cart.html` | Dedicated Craft Bag / Cart Page (Per-item checkout checkboxes, Select All, Quantity steppers, Stock Lock notice, Save for Later, Live Subtotal & Proceed to Checkout) |
| `wishlist.html` | Dedicated Saved Wishlist / Favourites Page (Gallery grid, In-stock vs Stock Out states, Add to Bag, Buy Now, Add All In-Stock to Bag) |
| `login.html` | Split-Screen & Modal-Ready Sign In (Google OAuth + Credentials) |
| `register.html` | Registration with Role Selector (`Customer` vs `Artisan / Shop Owner`) |
| `forget-password.html` | Email Password Reset Flow |
| `profile.html` | Role-separated Profile (**Artisan / Shop Owner** vs **Customer Account**) with **Live Inline Pencil-Icon Editing** |
| `paymentProcess.html` | Dedicated Checkout & Payment Page (NOT Cart) with Multi-Item Quantity Edit `<dialog>`, Saved Radio Address Manager (`+ Add New Address`), and Custom Calendar Date Picker |
| `success.html` | Order Confirmation, Itemized Summary & PDF Invoice Download CTA |
| `bookings.html` | Orders Hub with Dual Tabs: **My Purchases** (Customer) & **Incoming Shop Orders** (Artisan Status Manager) |
| `create.html` | Artisan Add/Edit Product Studio (ImageKit Drag & Drop Upload UI) |
| `manageList.html` | Artisan Inventory Management (KPI Stats, Search/Filter, Publish/Unpublish, Delete `<dialog>` Confirm) |
| `shops.html` | Registered Artisan Shops Directory |
| `shop-details.html` | Individual Artisan Shop Details / Storefront Page (Banner, Story, Workshop Info, Published Products Grid, Search/Sort & Pagination) |
| `about.html` | Static (SSG) DeshiCraft Heritage Mission Page |
