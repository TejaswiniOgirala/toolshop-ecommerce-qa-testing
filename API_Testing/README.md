# API Testing and Investigation

## Scope
API testing was performed using Swagger UI against the Toolshop E-Commerce API.

## Modules Covered
- Products
- Users
- Carts

## Testing Activities
- GET, POST, PUT and DELETE request exploration
- Positive and negative test scenarios
- HTTP status code verification
- Request and response validation
- Cart creation, product addition and deletion
- Investigation of unexpected responses

## Investigation Items
The following areas require further investigation:

1. Authenticated user endpoints returning HTTP 401.
2. Invalid product ID handling during cart operations.
3. Zero and negative quantity validation.
4. Unexpected HTML responses from cart endpoints.
5. Cart update endpoint returning HTTP 405.

These are investigation findings, not confirmed application defects.

## Detailed Results
Refer to `Toolshop_QA_Test_Cases.xlsx` in the repository root for the recorded test cases and results.
