---
name: User Story
about: Template for creating user stories for the product backlog
title: ''
labels: enhancement
assignees: ''
---

## User Story

**As a** [role],
**I need** [function],
**So that** [benefit].

---

## Acceptance Criteria

```gherkin
Given [context]
When [action]
Then [outcome]
```

---

## Story Details

| Field | Value |
|-------|-------|
| **Label** | `enhancement` or `technical debt` |
| **Story Points Estimate** | 1 / 2 / 3 / 5 / 8 |
| **Sprint / Milestone** | Sprint 1 |
| **Assigned To** | @your-github-username |
| **Column** | Product Backlog / Sprint Backlog / In Progress / Review/QA / Done |

---

## Example Stories

### Requirement 1 — Create a Product
**As a** store administrator,
**I need** the ability to create a product in the catalog,
**So that** new products can be made available to customers.

```gherkin
Given I am an authorized store administrator
When I submit a POST request with valid product details (name, description, price)
Then the product is saved to the catalog and a 201 Created response is returned
```
- **Label:** `enhancement`
- **Estimate:** 3 points

---

### Requirement 2 — Retrieve a Product
**As a** store administrator,
**I need** the ability to retrieve a product from the catalog,
**So that** I can view the details of any product.

```gherkin
Given a product exists in the catalog with a known ID
When I send a GET request with that product ID
Then the product details are returned with a 200 OK response
```
- **Label:** `enhancement`
- **Estimate:** 2 points

---

### Requirement 3 — Update a Product
**As a** store administrator,
**I need** the ability to update a product in the catalog,
**So that** I can keep product information accurate and current.

```gherkin
Given a product exists in the catalog with a known ID
When I send a PUT request with updated product details
Then the product is updated in the catalog and a 200 OK response is returned
```
- **Label:** `enhancement`
- **Estimate:** 3 points

---

### Requirement 4 — Delete a Product
**As a** store administrator,
**I need** the ability to delete a product from the catalog,
**So that** discontinued products can be removed from the catalog.

```gherkin
Given a product exists in the catalog with a known ID
When I send a DELETE request with that product ID
Then the product is permanently removed and a 204 No Content response is returned
```
- **Label:** `enhancement`
- **Estimate:** 2 points

---

### Requirement 5 — Like a Product
**As a** customer,
**I need** the ability to like a product in the catalog,
**So that** I can express positive feedback about a product.

```gherkin
Given a product exists in the catalog
When I send a PUT request to the like endpoint for that product
Then the product's like count is incremented and a 200 OK response is returned
```
- **Label:** `enhancement`
- **Estimate:** 2 points

---

### Requirement 6 — Dislike a Product
**As a** customer,
**I need** the ability to dislike a product in the catalog,
**So that** I can express negative feedback about a product.

```gherkin
Given a product exists in the catalog
When I send a PUT request to the dislike endpoint for that product
Then the product's dislike count is incremented and a 200 OK response is returned
```
- **Label:** `enhancement`
- **Estimate:** 2 points

---

### Requirement 7 — List All Products *(Icebox)*
**As a** customer,
**I need** the ability to list all products in the catalog,
**So that** I can browse all available products.

```gherkin
Given products exist in the catalog
When I send a GET request to the products endpoint
Then all products are returned in a list with a 200 OK response
```
- **Label:** `enhancement`
- **Estimate:** 3 points

---

### Requirement 8 — Query a Subset of Products *(Icebox)*
**As a** customer,
**I need** the ability to query a subset of products in the catalog,
**So that** I can filter products based on specific criteria.

```gherkin
Given products exist in the catalog
When I send a GET request with query parameters (e.g. category, price range)
Then only the matching products are returned with a 200 OK response
```
- **Label:** `enhancement`
- **Estimate:** 5 points

---

### Requirement 9 — Cloud Hosting *(Technical Debt)*
**As a** developer,
**I need** the application to be hosted in the cloud,
**So that** the catalog is publicly accessible and scalable.

```gherkin
Given the application is containerized and ready for deployment
When the deployment pipeline is triggered
Then the application is live and accessible via a public cloud URL
```
- **Label:** `technical debt`
- **Estimate:** 5 points

---

### Requirement 10 — Automated Deployment *(Technical Debt)*
**As a** developer,
**I need** automation to deploy new changes to the cloud,
**So that** updates reach production reliably without manual intervention.

```gherkin
Given new code is pushed to the main branch
When the CI/CD pipeline runs successfully
Then the updated application is automatically deployed to the cloud environment
```
- **Label:** `technical debt`
- **Estimate:** 5 points
