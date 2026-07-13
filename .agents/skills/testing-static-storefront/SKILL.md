---
name: testing-static-storefront
description: Test the static storefront end-to-end in Chrome. Use when verifying product discovery, cart behavior, persistence, or responsive layout changes.
---

# Testing the static storefront

## Devin Secrets Needed

- None.

## Setup

1. Confirm `index.html` is the current application entry point.
2. Start a dedicated local origin from the repository root:
   ```bash
   python3 -m http.server 4173 --bind 127.0.0.1
   ```
3. Open `http://127.0.0.1:4173` in the existing Chrome session.
4. Before testing cart behavior, use a clean cart state. Remove items through the UI when possible so cleanup is also verified.
5. Maximize Chrome before recording.

## Core UI flow

1. Verify the header, hero, category cards, and full product catalog render without broken images.
2. Search for a distinctive product term and confirm only the expected card remains.
3. Toggle a favorite and verify both the active icon state and toast feedback.
4. Add products from different filters and verify the cart count.
5. Open the cart and verify product names, quantities, exact subtotal arithmetic, and checkout enabled state.
6. Increase quantity, remove another item, and verify count and subtotal after each meaningful state change.
7. Close the cart, reload the page, and reopen it to verify `localStorage` persistence.
8. Remove the final item and verify the empty-cart message, `$0.00` subtotal, count `0`, and disabled checkout.

## Responsive check

1. Resize Chrome to approximately 520px wide.
2. Verify the search control moves to its own row and desktop-only account/category controls are hidden.
3. Scroll through categories and products; both should form a single readable column without page-level horizontal clipping.
4. Restore the maximized window after the check.

## Runtime checks and evidence

1. Inspect the browser console after the interaction sequence; report any uncaught errors.
2. Capture full-screen evidence for:
   - filtered search result,
   - populated cart before and after quantity edits,
   - persisted cart after reload,
   - empty-cart state,
   - narrow header and single-column products.
3. Record UI execution with setup, test-start, and consolidated assertion annotations.
4. Calculate expected subtotals from the current product data rather than reusing historical values.
