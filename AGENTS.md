# MageSuite_Swatchenator

## Overview

- Module: `MageSuite_Swatchenator`
- Namespace: `MageSuite\Swatchenator`
- Package: `creativestyle/magesuite-swatchenator`
- GitLab repo: `magesuite/swatchenator`
- Project: reusable MageSuite module, enabled by default (MGS-4197: required so `magesuite-back-in-stock` can offer subscriptions on out-of-stock variants)
- Depends on:
  - `Magento_Swatches`, `Magento_ConfigurableProduct`: plugged classes (declared)
  - `Magento_InventoryConfigurableProduct`: two plugins target its classes (not declared)
  - `Magento_CatalogInventory`, `Magento_Catalog`: stock status resource, stock config, product model (not declared)
  - theme-creativeshop: `Magento_Catalog/templates/product/view/addtocart.phtml` reads `has_all_children_not_salable`
- Admin config: MageSuite tab, section `swatchenator`, group `general`
- ACL: `MageSuite_Swatchenator::configuration`
- Config reader: `Helper/Configuration.php` (store scope)

## Summary

Keeps out-of-stock variants of configurable products visible on the PDP and product tiles: adds their options to the swatch renderer's JSON config and swatch config (sorted by the admin option order, disabled variants excluded), marks configurables as always salable, and removes MSI's salable filters from option and lowest-price selects. Adds a `has_all_children_not_salable` product flag for the theme, an option to hide the configurable's own stock status on the PDP, and an optimisation that loads only the attribute options used by the variants.

## Features

### 1. Out-of-stock options in swatch JSON (SCAFA-135, HAAR-4564)

- Entry: `Plugin/Swatches/Block/Product/Renderer/Configurable/AddOutOfStockOptionsToSwatches.php`, `afterGetJsonConfig` / `afterGetJsonSwatchConfig` on `Magento\Swatches\Block\Product\Renderer\Configurable`, global, sortOrder 10; logic in `Service/JsonConfigModifier.php`
- Config: `swatchenator/general/is_enabled`, default `1`
- Logic:
  - options missing from core `jsonConfig.attributes[*].options` are appended with `products: []`, so JS shows them as unavailable
  - options are re-sorted by the attribute option sort order from the admin (SCAFA-135), not by label
  - only enabled variants count (HAAR-4564); with "Display Out of Stock Products" on, `getUsedProducts()` is used, otherwise a used-product collection with `has_stock_status_filter` set so MSI does not drop out-of-stock children
  - missing swatch entries get type/value/thumb; image swatches and `use_product_image_for_swatch` use the variant's `swatch_image` or `image`
- Gotchas:
  - the variant collection is memoised in the shared service per configurable product id (KRG-1820, KRG-2918); `AddHasAllChildrenSalableFlag` reuses it
  - in `addOutOfStockProductsToJsonSwatchesConfig()` `$optionsToUpdate` is not reset per attribute, and the helper array's `index` key (product ids) is merged into the option ids sent to `getSwatchesByOptionsId()`; looks unintended

### 2. Configurable always salable, MSI filters skipped

- Entry: `etc/di.xml` (global, sortOrder 10):
  - `Plugin/ConfigurableProduct/Model/Product/Type/Configurable/MarkConfigurableAsSaleable.php`, `aroundIsSalable` -> `true`
  - `Plugin/InventoryConfigurableProduct/Plugin/Model/ResourceModel/Attribute/IsSalableOptionSelectBuilder/...`, `aroundAfterGetSelect` on MSI's plugin class (plugin on a plugin)
  - `Plugin/InventoryConfigurableProduct/Pricing/Price/LowestPriceOptionsProvider/StockStatusBaseSelectProcessor/...`, `aroundProcess` returns the select unchanged
- Config: `swatchenator/general/is_enabled`
- Gotchas:
  - with the module on, a configurable whose children are all out of stock or disabled is still salable in every area (cart, API); the theme hides add-to-cart via `has_all_children_not_salable`
  - lowest price is calculated over out-of-stock children too

### 3. `has_all_children_not_salable` flag (LP-1865)

- Entry: `Plugin/Catalog/Model/Product/AddHasAllChildrenSalableFlag.php`, `aroundGetData` on `Magento\Catalog\Model\Product`, global, sortOrder 10
- Logic:
  - only for key `has_all_children_not_salable`; non-configurables return `false`; configurables return `true` when no variant `isSalable()`
- Gotchas:
  - wraps every `Product::getData()` call in the application; keep the early return cheap
  - not gated by `is_enabled`

### 4. Hide configurable stock status (MGS-5478)

- Why: with the configurable always salable, the PDP showed "In stock" for sold-out products
- Entry: `Plugin/ConfigurableProduct/Block/Product/View/Type/Configurable/HideStockStatusForConfigurable.php`, `afterDisplayProductStockStatus`, `etc/frontend/di.xml`, sortOrder 100
- Config: `swatchenator/general/hide_configurable_stock_status`, default `0`; only with `is_enabled`

### 5. Fetch only used options (HAAR-4824)

- Why: attributes with thousands of options made PDP queries expensive
- Entry: `Plugin/Swatches/Helper/Data/OptimizeGetSwatches.php`, `aroundGetSwatchAttributesAsArray` on `Magento\Swatches\Helper\Data`, global, sortOrder 500; `JsonConfigModifier::getAttributeOptions()`
- Config: `swatchenator/general/fetch_specific`, default `0`
- Logic:
  - loads options via `getSource()->getSpecificOptions(<ids used by enabled variants + the product's own value>)`; falls back to all options on any exception
- Gotchas:
  - the swatch helper part works even with `is_enabled` off; the sort-order part only runs inside feature 1
  - `JsonConfigModifier::setFetchOnlySpecificOptionsFlag(true)` is never reset on the shared service

## Known inaccuracies

- `etc/module.xml` lacks `Magento_InventoryConfigurableProduct`, `Magento_CatalogInventory`, `Magento_Catalog` (see Depends on)
- Commit `1f1d326` is titled ZJ-668 (CookieFirst consent.js), but only changes this module's tests
- `Service/JsonConfigModifier.php` uses `json_encode()` / `json_decode()` instead of `SerializerInterface`
- `README.md` only links to a Confluence page

## Tests

- `Test/Integration/Plugin/Swatches/Block/Product/Renderer/Configurable/AddOutOfStockOptionsToSwatchesTest.php`: out-of-stock option added, admin sort order, disabled variant excluded, image swatch config
- `Test/Integration/Plugin/Catalog/Model/Product/AddHasAllChildrenSalableFlagTest.php`: flag for simple, configurable before/after children go out of stock
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-swatchenator/Test/` (run as in `mgs-cli`)
- Not covered: MSI select plugins, `MarkConfigurableAsSaleable`, `HideStockStatusForConfigurable`, `fetch_specific`; tests still use `@magentoConfigFixture` docblocks
