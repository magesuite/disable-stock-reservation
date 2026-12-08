# MageSuite_DisableStockReservation

## Overview

- Module: `MageSuite_DisableStockReservation`
- Namespace: `MageSuite\DisableStockReservation`
- Package: `creativestyle/magesuite-disable-stock-reservation`
- GitLab repo: `magesuite/disable-stock-reservation`
- Project: reusable MageSuite module (optional, installed per project)
- Depends on (none sequenced in `module.xml`):
  - MSI: `Magento_InventorySales`, `Magento_InventorySalesApi`, `Magento_InventorySourceSelectionApi`, `Magento_InventorySourceDeductionApi`, `Magento_Inventory`, `Magento_InventoryShippingAdminUi`, `Magento_InventoryShipping`
  - `Magento_Sales`, `Magento_SalesInventory`, `Magento_CatalogInventory`: plugins and observers it disables

## Summary

Replaces Magento MSI's reservation mechanism with immediate source deduction: when an order is placed, the ordered quantity is deducted from the sources right away (via the default source selection algorithm) and no `inventory_reservation` rows are written for any sales event. Cancelled orders return the deducted quantity to the highest-priority enabled source, and shipments, credit memos and core compensation logic no longer touch stock.

## Features

### 1. No reservations (KRG-1872, IPET-2018, FR-731)

- Why: with reservations, products with stock 1 were sold out during payment redirects and orders got cancelled; later, leftover MSI handlers kept writing reservations (credit memo, Mollie `order_uncanceled`)
- Entry: `etc/di.xml` (global):
  - `Plugin/InventorySales/Model/PlaceReservationsForSalesEvent/PreventReservation.php`, `aroundExecute` on `Magento\InventorySales\Model\PlaceReservationsForSalesEvent`, sortOrder 1, never calls `$proceed`
  - disabled core plugins: `inventory_reservations_placement` (order placement), `process_return_product_qty_on_credit_memo`, `deduct_source_item_quantity_on_refund`, `process_back_item_qty`
  - disabled core observers (`etc/events.xml`): `inventory_sales_source_deduction_processor` (shipment), `deduct_source_item_quantity_on_refund` (credit memo)
- Logic:
  - every reservation, whatever the event type or caller (third-party payment modules included), is dropped
- Gotchas:
  - salable qty equals source qty; there is no buffer for unpaid orders
  - credit memos with "Return to Stock" create no reservation and the module returns nothing to the source; the test only asserts that no reservation exists

### 2. Deduction on order placement

- Entry: observer `remove_quantities_from_stock` on `sales_order_save_after` -> `Observer/ReduceSaleableQuantity.php` -> `Service/SourceDeductionManager.php`
- Logic:
  - runs once per new order (no `origData('entity_id')`, plus an in-process list of processed IDs)
  - `Model/InventoryRequestFromOrderFactory.php` builds the request from leaf items (`Model/Sales/Order/ItemValidation.php` skips deleted, parent, zero-qty and virtual items), summing qty per SKU; SKU falls back to the product SKU
  - default source selection algorithm picks sources, core `ReturnProcessor\GetSourceDeductionRequestFromSourceSelection` builds the requests, `SourceDeductionService` deducts
- Gotchas:
  - `InventoryRequestFromOrderFactory` is a public extension point (IPET-1787: projects plug it to prefer a source)
  - ordering more than the source holds throws during order save
  - `Plugin/InventorySourceSelectionApi/Model/CastSkusToStrings.php` casts SKUs to strings before `GetInStockSourceItemsBySkusAndSortedSource` (numeric SKUs)

### 3. Return to stock on cancel (MGP-701, MGP-1129, FR-697)

- Entry: observer `return_canceled_items_back_to_stock` on `order_cancel_after` and `return_order_items_back_to_stock` on the module's own event `magesuite_disable_stock_reservation_return_order_stock` -> `Observer/ProcessBackToStock.php`
- Logic:
  - `Service/GetItemsToReturn.php`: qty ordered minus qty backordered per valid item, only SKUs that still exist in `catalog_product_entity`
  - the whole qty goes back to the first enabled source of the website's stock (by priority) via a negative source deduction with event `order_canceled`
  - SKUs without a source item in that source are skipped silently
- Gotchas:
  - the original source of the deduction is not remembered; multi-source stock may get the return in a different source
  - `magesuite_disable_stock_reservation_return_order_stock` (FR-697, revocation button) is dispatched nowhere in `vendor/creativestyle` or `app/code`; it is a hook for other code and expects `order` in the event data

### 4. Shipping without source selection (MGS-5398)

- Why: after Magento 2.4.7 the admin "Ship" flow required source selection and failed because the stock was already deducted at order time
- Entry: `Plugin/Magento/InventoryShippingAdminUi/Model/IsOrderSourceManageable/SkipSourceSelection.php`, `afterExecute` returns `false`, sortOrder 10

### 5. REST/SOAP order authorization plugin disabled (MGS-5299)

- Entry: `etc/webapi_rest/di.xml`, `etc/webapi_soap/di.xml` disable plugin `authorization` on `Magento\Sales\Model\ResourceModel\Order`
- Why: logged-in customers got HTTP 400 on payment in checkout after the core plugin (customer-ID check after order load) was introduced; the exact failing call is not documented
- Gotchas:
  - this removes a core security check for order loads in the web API areas for the whole shop

## Dead code

- `Plugin/InventorySalesApi/Api/PreventAddingDefaultCompensation.php` (plugin on `PlaceReservationsForSalesEventInterface`, sortOrder 2) never runs: `PreventReservation` (sortOrder 1) on the implementation stops the chain before it. Kept by registration; removal needs a decision

## Known inaccuracies

- `composer.json` description ("adds compensation for reservations") describes an older approach; reservations are now prevented entirely
- `etc/changelog.xml` has a single entry (1.1.10, MGP-1129); later changes are not listed
- `module.xml` has no sequence although all logic depends on MSI and Sales modules

## Tests

- `Test/Integration/`: deduction after order (simple, configurable, bundle, multi-website stocks, insufficient qty), return on cancel incl. deleted product and backordered items, no reservation after shipment/credit memo, `PreventReservation` blocks direct reservations, default compensation
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-disable-stock-reservation/Test/Integration/` (run as in `mgs-cli`)
