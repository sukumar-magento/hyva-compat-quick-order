# Mage2Expert Quick Order – Hyvä Compatibility

Makes [Mage2Expert Quick Order](https://magentoexpert.co.in/extensions/quick-order.html) work on stores that
use the [Hyvä Theme](https://www.hyva.io/).

The base module stays responsible for all features, product search, option handling and admin settings.
This module only replaces its Luma (RequireJS / jQuery / Magento UI modal) storefront code with a Hyvä
version built on Alpine.js and Tailwind CSS, so no RequireJS is loaded on Hyvä pages.

## Requirements

- Magento Open Source / Adobe Commerce 2.4.4 or later, PHP 8.1 – 8.5
- [Mage2Expert Quick Order](https://magentoexpert.co.in/extensions/quick-order.html) (`mage2expert/module-quick-order`) 1.x
- Hyvä Theme with `hyva-themes/magento2-compat-module-fallback`

## Installation

```bash
composer require mage2expert/hyva-compat-quick-order
bin/magento setup:upgrade
bin/magento setup:di:compile          # production mode
bin/magento hyva:config:generate
```

Then rebuild your Hyvä theme's CSS so the module's styles are included:

```bash
cd app/design/frontend/<Vendor>/<theme>/web/tailwind
npm run build
```

In production mode, finish with `bin/magento setup:static-content:deploy` and `bin/magento cache:flush`.

## What it supports on Hyvä

Everything configured under **Stores → Configuration → Magento Expert → Quick Order**:

- Quick Order page at the configured URL key, with customer group / guest access rules
- "Quick Order" link (with its label) in Hyvä's header customer menu
- Product search by SKU or name with keyboard support (arrow keys, Enter, Escape)
- Configurable, bundle and custom option products: "Select Options" dialog, selected options shown on the row
- Default and maximum rows, Add Row, Clear All, remove row, qty steppers with qty increments
- Prices with special and tier prices, out-of-stock notice, row subtotals and order total
- CSV import and sample CSV download, pasted SKU list
- Add to Cart and Add to Cart & Checkout, with the configured redirect after adding
- Works with Hyvä's Content Security Policy (strict CSP) mode

## How it works

On Hyvä themes the Quick Order page template is replaced by an Alpine.js version that talks to the base
module's controllers. Luma themes keep using the base module unchanged.

## Support

Magento Expert – <https://magentoexpert.co.in> – sukumargorai@gmail.com
