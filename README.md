# Farmers Market Testing

API and UI test automation portfolio for the Farmers Market web application, a platform where farmers list agricultural products and buyers browse, add to cart and place orders.

## Contents

| Folder | Focus | Tools |
|---|---|---|
| [01-api-testing](01-api-testing/README.md) | REST API testing and database validation | Postman, Supabase PostgreSQL |
| [02-automation-testing](02-automation-testing/README.md) | End-to-end UI automation of the buyer flow | Playwright, TypeScript |

## Results at a Glance

| Area | Scope | Outcome |
|---|---|---|
| API testing | 23 requests, 34 assertions | 30 passed, 4 failed (4 defects found) |
| UI automation | 3 scenarios across 3 browsers | All passed on Chromium, Firefox and WebKit |

## Key Findings

- Negative price and negative quantity return `500 Internal Server Error` instead of a validation error.
- A whitespace-only product name is accepted and saved.
- A decimal quantity (`5.5`) is accepted.

Full details are in the [API testing report](01-api-testing/README.md#4-defects-found).

## Skills Demonstrated

- REST API testing: positive, negative and boundary cases
- Writing Postman test scripts in JavaScript
- Database validation with SQL
- End-to-end test automation with Playwright and TypeScript
- Cross-browser testing
- Defect reporting

## Tech Stack

Postman, Playwright, TypeScript, Node.js, Supabase PostgreSQL, Git, GitHub, VS Code

## Repository Structure

```text
farmers-market-testing/
├── 01-api-testing/
│   ├── README.md
│   ├── farmers-market.postman_collection.json
│   └── screenshots/
├── 02-automation-testing/
│   ├── README.md
│   ├── playwright.config.ts
│   └── tests/
│       └── add-to-cart.spec.ts
└── README.md
```