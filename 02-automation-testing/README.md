# UI Automation: Buyer Flow (Playwright + TypeScript)

End-to-end tests for the buyer workflow of the Farmers Market web application.

## Tools

- Playwright
- TypeScript
- Node.js
- Visual Studio Code

## Automated Scenarios

Spec file: [tests/add-to-cart.spec.ts](tests/add-to-cart.spec.ts)

### 1. Authentication required to add to cart
- An unauthenticated user adds a product to the cart.
- The user is redirected to the login page.

### 2. Add product to cart
- Log in as a buyer with valid credentials.
- Add a product to the cart and open the cart page.
- Verify the selected product is displayed.

### 3. Buyer checkout
- Log in as a buyer and add a product to the cart.
- Enter customer details, then complete the shipping and payment steps.
- Place the order.
- Verify the success response and the redirect to the products page.

## Cross-Browser Results

| Browser | Result |
|---|---|
| Chromium | Passed |
| Firefox | Passed |
| WebKit | Passed |

## Prerequisites

- Node.js 18 or later
- Farmers Market application running locally
- A buyer test account

## How to Run

```bash
npm install
npx playwright install
npx playwright test
```

Run in a single browser:

```bash
npx playwright test --project=chromium
```

Open the HTML report:

```bash
npx playwright show-report
```

## Project Structure

```text
02-automation-testing/
├── tests/
│   └── add-to-cart.spec.ts
├── playwright.config.ts
└── README.md
```
