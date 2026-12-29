# BlueFairy_CartProductsHyva

Hyva theme companion for `BlueFairy_CartProducts` (`bluefairy/module-cart-products`). Replaces the Luma export button with a self-contained Alpine.js component.

---

## Requirements

- Magento 2.4.8 or 2.4.9 (`magento/framework ~103.0.8`).
- PHP `php ^8.3` (the version constraint in `composer.json`), within the PHP versions your Magento release supports.
- `BlueFairy_CartProducts` **1.1.0 or later** (core module — must be installed first). Releases 1.0.4 and 1.0.5 of this package do not declare that minimum (they accept any 1.x core). If an older core is installed, update both together with a pinned requirement: `composer require bluefairy/module-cart-products-hyva:^1.1.0 -W`.
- On Magento 2.4.8, install this package and the core at 1.1.0 or later and pin the version as above. The 1.0.3 releases declare no Magento constraint. **Do not install the 1.0.3 releases.**
- Hyva Theme (`hyva-themes/magento2-theme-module` `^1.5`)
- The Alpine.js component's tests are Jest unit tests; this package has no integration tests of its own.

---

## Installation

This companion is free and on public Packagist. The core module it extends,
`bluefairy/module-cart-products`, is a paid extension. Install it first, from
wherever you bought it: your Private Packagist repository, or the Adobe Commerce Marketplace with your
Marketplace access keys. Without that, `composer require` stops because it cannot find the package.

```bash
composer require bluefairy/module-cart-products-hyva
php bin/magento module:enable BlueFairy_CartProducts BlueFairy_CartProductsHyva
php bin/magento setup:upgrade
php -d memory_limit=2G bin/magento setup:di:compile
```

Then rebuild the Hyvä theme's CSS, so that the utility classes this module's templates use are in the
compiled stylesheet. Run your theme's build
command, for example `npm run build`, in the theme's `web/tailwind` directory:

```bash
php bin/magento hyva:config:generate
cd app/design/frontend/<Vendor>/<theme>/web/tailwind
npm run build
```

Deploy static content after the stylesheet has been rebuilt, never before: in production mode the store
serves the deployed copy. Back in the Magento project root:

```bash
# Production mode only
php bin/magento setup:static-content:deploy
php bin/magento cache:flush
```

---

## What It Does

When this module is enabled:

1. The Luma export button block (`bluefairy.cartproducts.export`) is **removed** from the layout via `remove="true"`.
2. A new Alpine.js export button block (`bluefairy.cartproducts.hyva.export`) is **injected** into `checkout.cart.order.actions`, a block of the cart items form. In the Hyvä default theme (`hyva-themes/magento2-default-theme` 1.5.2) that block is rendered inside the cart form's actions toolbar, after the Update Shopping Cart button (and the clear-cart button when it is enabled); a custom theme may place it differently. In the markup it comes after the Update Shopping Cart button, but the default theme's `.actions-toolbar` rule sets `flex-direction: row-reverse` from the `md` breakpoint (`web/tailwind/components/actions-toolbar.css`), which places the button to the left of Update Shopping Cart. If a custom theme has no such block, add an equivalent `referenceBlock` for the theme's cart action area.

The button uses the same backend endpoint (`POST /bluefairy_cartproducts/cart/export`) and the same `ExportButton` ViewModel from the core module. Only the frontend rendering changes.

---

## Hyva-Specific Implementation

| Concern | Luma approach | Hyva approach |
|---------|---------------|---------------|
| Form key | `formkey` block inside an uncached block | `window.hyva.getFormKey()` at runtime |
| JavaScript | Inline `<script>` with vanilla `fetch()` | Alpine.js `x-data` component |
| URL escaping | `$escaper->escapeUrl()` | `$escaper->escapeHtmlAttr()` (in the `data-url` attribute) |
| State management | DOM manipulation | Alpine.js reactive properties (`loading`, `downloaded`, `error`) |
| Flash prevention | CSS (the error message is hidden by default) | `x-cloak` directive |
| Strict CSP | Not applicable | Works with Hyvä strict CSP: the script is registered with `$hyvaCsp->registerInlineScript()`, and the component is registered with `Alpine.data` |

---

## Configuration

This module has no separate configuration. It inherits all settings from the core module:

- **Stores → Configuration → Sales → Cart Products**

The `canExport()` ViewModel gate controls whether the button renders. If the feature is disabled or the user is a guest without permission, the template outputs nothing.

---

## Template

The Alpine.js component is defined in:

```
view/frontend/templates/cart/export-button.phtml
```

### Component API

The template registers an Alpine component named `cartExport` with `Alpine.data`, and the button's wrapper uses it as `x-data="cartExport"`. The component reads the export URL from the wrapper's `data-url` attribute and the error text from `data-error-message`.

```javascript
cartExport {
    loading: false,      // true while fetch is in progress
    downloaded: false,    // true for 2s after successful download
    error: null,          // error message string on failure
    idle()                // true when neither loading nor downloaded
    busy()                // 'true' or 'false', for aria-busy
    download()            // triggers the export
}
```

### Button States

- **Default:** "Export Cart" — ready to click
- **Loading:** "Exporting…" — button disabled, fetch in progress
- **Success:** "Downloaded" — shown for 2 seconds, then resets
- **Error:** Inline red error message below the button with `role="alert"`

---

## Disabling

```bash
php bin/magento module:disable BlueFairy_CartProductsHyva
php bin/magento cache:flush
```

When disabled, the Luma export button from the core module will render instead.

---

## Troubleshooting

**Export button does not appear on Hyva cart page**
- Verify both `BlueFairy_CartProducts` and `BlueFairy_CartProductsHyva` are enabled.
- Verify the feature is enabled in admin configuration.
- Flush the cache: `php bin/magento cache:flush`.

**Two export buttons appear**
- This should not happen — the layout XML removes the Luma block. If it does, check for layout XML conflicts from other modules. Run `php bin/magento dev:template-hints:enable` to identify which templates are rendering.

**Form key errors / CSRF failures**
- Ensure `window.hyva` is available on the page. The Hyva theme must be active.
