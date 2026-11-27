# My own e-commerce, instead of Shopify

**Replaces:** Shopify and a web developer

![My jewellery shop, sukujewellery.com](images/vv-suku-shop.jpg)
*The live shop home page.*

## The problem

The jewellery shop ran on Shopify: a monthly subscription, theme limits, and paying again for every change.

## What I built

- 27 product pages built from one product list, so a price change is one edit.
- Card payments, with prices checked on the server so they can’t be changed in the browser.
- Order emails, a first-order discount for new customers only, and Google search set up.
- Every old Shopify address forwards to its new page, so no search traffic was lost.

## How it works

```mermaid
flowchart LR
    P[Product list] --> B[Build: 27 pages,<br/>sitemap, redirects]
    C[Basket] --> S[Server price check]
    S --> X[Card payment]
    X --> E[Order email]
```

## Result

Live, taking card payments and shipping worldwide, with no shop platform and no developer.

## Your version

A shop that’s fully yours, built around how you sell.

Live at [sukujewellery.com](https://sukujewellery.com).

## A short excerpt

Prices are never trusted from the browser. The server looks up every item in its own price list before the payment is created.

```javascript
  // ── SERVER-SIDE PRICE CALCULATION ────────────────────────────────────────
  const pricedItems = [];
  for (const item of items) {
    if (!item.id || typeof item.opts !== 'object') {
      return { statusCode: 400, headers, body: JSON.stringify({ error: `Invalid item format` }) };
    }
    const idr = lookupPrice(item.id, item.opts);
    if (idr === null) {
      return { statusCode: 400, headers, body: JSON.stringify({ error: `Unknown product: ${item.id}` }) };
    }
    pricedItems.push({ name: item.name, variant: item.variant, idr });
  }
```

*A few lines from the real code, to show how I think. The full system is private.*

---

© 2026 Valentina Vecchio. All rights reserved. Shown for portfolio viewing only: no permission is given to copy, reuse or redistribute any part of this repository.
