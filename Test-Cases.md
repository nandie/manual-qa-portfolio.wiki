# Test Cases

Test cases for Sauce Demo, covering Login, Product Browsing, Cart, and Checkout. Each will be executed manually and updated with Actual Result and Pass/Fail once run.

## Login

| ID | Test Case | Steps | Expected Result | Actual Result | Pass/Fail |
|----|-----------|-------|------------------|----------------|-----------|
| TC-01 | Valid login | 1. Go to saucedemo.com 2. Enter `standard_user` / `secret_sauce` 3. Click Login | User is redirected to the product listing page | Redirected to /inventory.html, all products displayed correctly | Pass |
| TC-02 | Invalid password | 1. Enter `standard_user` / wrong password 2. Click Login | Error message is shown, login is rejected | Error shown: "Epic sadface: Username and password do not match any user in this service." Login rejected | Pass |
| TC-03 | Locked out user | 1. Enter `locked_out_user` / `secret_sauce` 2. Click Login | Error message indicates the user has been locked out | Error shown: "Epic sadface: Sorry, this user has been locked out." Login rejected | Pass |
| TC-04 | Empty credentials | 1. Leave username/password blank 2. Click Login | Error message prompts for required fields | Error shown: "Epic sadface: Username is required." Login rejected | Pass |

## Product Browsing

| ID | Test Case | Steps | Expected Result | Actual Result | Pass/Fail |
|----|-----------|-------|------------------|----------------|-----------|
| TC-05 | Product list displays | 1. Log in as standard_user | All 6 products display with name, image, price, description | All products displayed correctly with name, image, price, and description | Pass |
| TC-06 | Sort by price (low to high) | 1. Select "Price (low to high)" from sort dropdown | Products reorder from lowest to highest price | Products reordered correctly: $7.99, $9.99, $15.99, $15.99... | Pass |
| TC-07 | Sort by name (A to Z) | 1. Select "Name (A to Z)" from sort dropdown | Products reorder alphabetically | Products reordered correctly alphabetically A-Z | Pass |
| TC-08 | View product detail | 1. Click a product name/image | Product detail page opens with full description and price | Detail page opened at /inventory-item.html?id=4 with full description and $29.99 price | Pass |

## Cart

| ID | Test Case | Steps | Expected Result | Actual Result | Pass/Fail |
|----|-----------|-------|------------------|----------------|-----------|
| TC-09 | Add item to cart | 1. Click "Add to cart" on a product | Cart icon updates with item count; button changes to "Remove" | Cart icon updated to show 1; button changed to "Remove" | Pass |
| TC-10 | Remove item from cart | 1. Click "Remove" on an added item | Item is removed, cart count decreases | Item removed, cart badge cleared, button reverted to "Add to cart" | Pass |
| TC-11 | Cart persists across pages | 1. Add item 2. Navigate to product detail and back | Item remains in cart | Item remained in cart, badge still showed 1 after navigating away and back | Pass |
| TC-12 | View cart contents | 1. Click cart icon | Cart page lists all added items with correct names/prices | Cart page displayed item with correct qty (1), name, and price ($29.99) | Pass |

## Checkout


| ID | Test Case | Steps | Expected Result | Actual Result | Pass/Fail |
|----|-----------|-------|------------------|----------------|-----------|
| TC-13 | Complete checkout with valid info | 1. Add item to cart 2. Click Checkout 3. Fill in first name, last name, zip 4. Click Continue 5. Click Finish | Order completes, confirmation message is shown | Order completed, confirmation shown: "Thank you for your order! Your order has been dispatched..." | Pass |
| TC-14 | Checkout with missing info | 1. Go to checkout info page 2. Leave a required field blank 3. Click Continue | Error message prompts for the missing field | Error shown: "Error: Last Name is required." Continue blocked | Pass |
| TC-15 | Cancel checkout | 1. Start checkout 2. Click Cancel | User is returned to the cart/product page, no order placed | Returned to cart page, item still present, no order placed | Pass |
| TC-16 | Order summary accuracy | 1. Add 2+ items 2. Proceed to checkout overview | Item total, tax, and total match the items in cart | Item total $29.99, tax $2.40, total $32.39 — all correctly calculated | Pass |
## Problem User (Known Bug Hunting)

## Problem User (Known Bug Hunting)

| ID | Test Case | Steps | Expected Result | Actual Result | Pass/Fail |
|----|-----------|-------|------------------|----------------|-----------|
| TC-17 | Login as problem_user | 1. Log in with `problem_user` / `secret_sauce` | Should behave like standard_user | Login succeeded, redirected to product page normally | Pass |
| TC-18 | Product images (problem_user) | 1. Browse products as problem_user | Product images should be unique per product | All products displayed the same incorrect image (a dog holding a tennis ball) instead of their correct unique photos | Fail |
| TC-19 | Add to cart (problem_user) | 1. Try adding items to cart as problem_user | Items should add correctly | Item added successfully, cart count updated to 2, button changed to "Remove" | Pass |