# E-Commerce API Automation Testing Suite

This repository contains a comprehensive API testing suite built using **Postman** to validate the backend endpoints of an e-commerce platform.

## Features Tested
- **Authentication:** User registration, login, and token generation.
- **Product Management:** GET all products, search functionality, and filtering.
- **Cart & Checkout:** Adding items to cart, updating quantities, and processing orders (including positive and negative edge cases).

## Tech Stack & Tools
- [Postman](https://www.postman.com/) - Tool for API development and testing.
- JavaScript - Used for writing dynamic pre-request scripts and test assertions.

## How to Run the Tests Locally

### Prerequisites
Make sure you have [Postman Desktop App](https://www.postman.com/downloads/) installed.

### Steps to Import:
1. **Clone or Download** this repository to your machine.
2. Open Postman.
3. Click the **Import** button in the top-left corner.
4. Select the `ecommerce-api-collection.json` file from this repository.
5. *(If applicable)* Import the environment `.json` file as well and select it as your active environment in the top-right dropdown.
6. Open the **Collection Runner**, click **Run**, and watch the assertions execute!
