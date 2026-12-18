# Pasha Group online store

An online store and admin panel I designed and built for **Pasha Group (პაშა გრუპი)**, a Georgian company selling tiles, steel and fire-rated doors, and pool care products.

The site is bilingual (Georgian and English), works on phones and desktops, and is built for search engines from the ground up.

> The source code is private. This repository shows what the project looks like and what it does.

![Homepage](screenshots/01-home.png)

## What it does

**Storefront**
- Catalog with categories and subcategories, filters, sorting and a mega menu
- Search with live suggestions
- Product pages with a photo gallery, specs and related products
- "Price on request" products with request-a-price and call-me-back forms
- Wishlist, product comparison and recently viewed products
- Cart and checkout, with a map pin for the delivery address
- Store locator with an interactive map
- Georgian and English versions of every page

**Admin panel**
- Dashboard with revenue, orders, stock and search statistics
- Orders, customers, leads, reviews and back-in-stock alerts
- Products, categories, brands and photo uploads (converted to WebP automatically)
- Homepage builder: banners, sections and their order
- Edit every text on the site and every info page, in both languages
- SEO tools: titles, descriptions and keywords per page
- Admin users with roles and permissions, plus an audit log of every change
- Light and dark theme

**Under the hood**
- SEO: clean URLs, meta tags, hreflang, structured data (JSON-LD), sitemap and robots.txt
- Security: CSRF protection, hashed passwords, login rate limiting and prepared SQL statements
- Fast pages: lazy-loaded images, small WebP thumbnails, no heavy frameworks

## Screenshots

| Category page | Product page |
|---|---|
| ![Category](screenshots/02-category.png) | ![Product](screenshots/03-product.png) |

| Store locator | Admin: products |
|---|---|
| ![Stores](screenshots/04-stores.png) | ![Admin](screenshots/05-admin-products.png) |

<p align="center"><img src="screenshots/06-mobile.png" width="320" alt="Mobile homepage"></p>

## Built with

PHP 8 (custom MVC, no framework), MySQL / MariaDB, vanilla JavaScript and CSS, Leaflet with OpenStreetMap.

## Contact

Want something similar? Reach out through my GitHub profile.
