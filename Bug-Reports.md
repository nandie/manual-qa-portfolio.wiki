# Bug Reports

## BUG-01: Incorrect product images displayed for problem_user

**Severity:** Medium
**Priority:** Medium
**Status:** Open
**Reported by:** Nandipha
**Date found:** 2026-09-23
**Related Test Case:** TC-18

### Environment
- **URL:** https://www.saucedemo.com
- **Browser:** Firefox (latest)
- **OS:** Linux
- **User account:** problem_user

### Steps to Reproduce
1. Go to https://www.saucedemo.com
2. Log in with username `problem_user` and password `secret_sauce`
3. Observe the product listing page (Products / inventory page)

### Expected Result
Each product should display its own correct, unique image (e.g. backpack, bike light, t-shirt, jacket).

### Actual Result
Every product on the listing page displays the same incorrect image — a photo of a dog holding a tennis ball — instead of its actual product photo.

### Impact
Users cannot visually identify or distinguish between products, which would significantly harm usability and trust in a real e-commerce context. Product-image mismatch could also lead to customers ordering the wrong item.

### Additional Notes
This issue does not affect the same products when browsed under `standard_user`, indicating it is specific to how the `problem_user` account renders images (likely from a deliberate front-end bug for this test account).