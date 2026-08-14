# Aurelia — Luxury Jewelry Shopify Theme

Custom Shopify Online Store 2.0 theme built on **[Shopify Dawn](https://github.com/Shopify/dawn)** for portfolio / client demos.

## Project idea

**Luxury Jewelry Store** with a minimal black/white premium UI, gold metal accents, custom hero, collection spotlight, brand story, AJAX cart drawer, and quick-add product cards.

## What’s customized

| Area | Change |
| --- | --- |
| Theme identity | Renamed to **Aurelia Luxury Jewelry** |
| Colors | Black / white / charcoal + soft metal accent |
| Typography | Playfair Display + Jost |
| Homepage | Custom luxury hero, collection spotlight, best sellers, story, newsletter |
| Cart | Drawer (AJAX) + quick add |
| CSS | `assets/aurelia-luxury.css` |

### New sections

- `sections/luxury-hero.liquid`
- `sections/collection-spotlight.liquid`
- `sections/jewelry-story.liquid`

## Setup (Shopify CLI)

```bash
# Install CLI once
npm install -g @shopify/cli @shopify/theme

cd luxury-jewelry-dawn
shopify theme dev --store your-store.myshopify.com
```

Then open the preview URL Shopify CLI prints.

### Push to a development theme

```bash
shopify theme push --unpublished
```

## Suggested store catalog

Create collections and sample products in Shopify admin:

- Rings
- Necklaces
- Earrings
- Best Sellers

Link those collections in **Theme editor → Collection spotlight**.

## Base theme

Upstream: https://github.com/Shopify/dawn

```bash
git remote add upstream https://github.com/Shopify/dawn.git
git fetch upstream
```

## Portfolio title

**Luxury Jewelry Shopify Store — Custom Dawn Theme (Aurelia)**

## Next polish (optional)

- Wishlist metafields / app
- Product zoom gallery styling
- Instagram gallery section
- Custom product page layout for jewelry specs (metal, carat, size guide)
