# Test Plan

## 1. Introduction
This document outlines the test plan for manually testing [Sauce Demo](https://www.saucedemo.com), a demo e-commerce application used for QA practice. The goal is to verify core functionality across login, product browsing, cart, and checkout, and to identify and document any defects.

## 2. Objectives
- Verify that key user flows (login, browsing, cart, checkout) work as expected
- Identify functional and UI defects through structured manual testing
- Document findings in a clear, reproducible format (test cases, bug reports, summary)

## 3. Scope

### In Scope
- Login functionality (valid and invalid credentials, all provided test user accounts)
- Product listing and sorting
- Adding/removing items from the cart
- Checkout flow (customer info, order review, order completion)

### Out of Scope
- Performance/load testing
- Security testing
- Automated testing
- Backend/API testing

## 4. Test Approach
Testing will be conducted manually, following written test cases. Each test case will be executed step-by-step, with actual results compared against expected results. Any deviation will be logged as a bug report.

Special attention will be given to the `problem_user` account, which is known to contain intentional UI bugs — useful for producing genuine, reproducible defect reports.

## 5. Test Environment
- **Application URL:** https://www.saucedemo.com
- **Browser(s):** Firefox (latest)
- **OS:** Linux
- **Test accounts:** standard_user, locked_out_user, problem_user, performance_glitch_user (all with password `secret_sauce`)

## 6. Test Deliverables
- Test Cases (this Wiki)
- Bug Reports (this Wiki)
- Test Summary Report (this Wiki)

## 7. Entry/Exit Criteria
- **Entry:** Application is accessible, test accounts are known and working
- **Exit:** All planned test cases executed, all found bugs documented, summary report completed
