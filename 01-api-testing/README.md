# API Testing: Farmers Market (Postman)

REST API testing of the product endpoints, with database validation in Supabase PostgreSQL.

## 1. Overview

| | |
|---|---|
| Application | Farmers Market web application |
| Base URL | `http://localhost:8080/api` |
| Tools | Postman (Collection Runner), Supabase PostgreSQL, SQL Editor |
| Collection | [farmers-market.postman_collection.json](farmers-market.postman_collection.json) |

## 2. Coverage

23 requests across four endpoints.

### POST /products: Create product (15)
- Valid fields
- Missing name, price, quantity, farmer ID, unit, category
- Whitespace-only name
- Long product name
- Zero price, negative price, negative quantity
- Invalid farmer ID
- Decimal quantity, decimal price

### GET /products: Retrieve products (3)
- All products
- Products by valid farmer ID
- Products by non-numeric farmer ID

### PUT /products/{id}: Update product (3)
- Valid product ID
- Invalid product ID
- Missing required field

### DELETE /products/{id}: Delete product (2)
- Valid product ID
- Invalid product ID

Each request has test scripts checking status codes, response format, response time and response data where relevant.

## 3. Test Execution Summary

**Tool:** Postman Collection Runner, 1 iteration

| Assertions | Passed | Failed | Pass rate | Avg. response time |
|---|---|---|---|---|
| 34 | 30 | 4 | 88.2% | 211 ms |

## 4. Defects Found

| ID | Scenario | Expected | Actual | Severity |
|---|---|---|---|---|
| BUG-001 | POST with whitespace-only name | 400 / 422 | 201 Created | Medium |
| BUG-002 | POST with negative price | 400 / 422 | 500 Internal Server Error | Medium |
| BUG-003 | POST with negative quantity | 400 / 422 | 500 Internal Server Error | Medium |
| BUG-004 | POST with decimal quantity | 400 / 422 | 201 Created | Low |

### BUG-001: Whitespace-only product name is accepted
- **Steps:** Send `POST /api/products` with `"name": " "` and valid other fields.
- **Expected:** 400 or 422 with a validation message.
- **Actual:** 201 Created and the product is saved.

### BUG-002: Negative price returns 500
- **Steps:** Send `POST /api/products` with `"price": -100` and valid other fields.
- **Expected:** 400 or 422 with a validation message.
- **Actual:** 500 Internal Server Error.
- **Impact:** Invalid input is not validated at the API layer, and the client receives a server error instead of an actionable message.

### BUG-003: Negative quantity returns 500
- **Steps:** Send `POST /api/products` with `"quantity": -5` and valid other fields.
- **Expected:** 400 or 422 with a validation message.
- **Actual:** 500 Internal Server Error.

### BUG-004: Decimal quantity is accepted
- **Steps:** Send `POST /api/products` with `"quantity": 5.5` and valid other fields.
- **Expected:** 400 or 422, since quantity is a whole number.
- **Actual:** 201 Created.

## 5. Database Validation

Database: Supabase PostgreSQL, table `products`.

| Operation | Validation | Result |
|---|---|---|
| POST | Newly created product exists in the table | Passed |
| PUT | Updated values are saved | Passed |
| DELETE | Deleted product no longer exists | Passed |

## 6. Evidence

- `screenshots/post-database-validation.png`
- `screenshots/put-database-validation.png`
- `screenshots/delete-database-validation.png`
- `screenshots/postman-execution.mp4`

