# QA-Engineer-API-Assessment---Faizan-Shaikh-
 This repository contains a Postman test suite created for a QA Engineer interview assignment. The tests are built to validate key functionalities of the (https://gorest.co.in/) using automated API checks.

## Objectives

  This collection demonstrates:
  
  1. **Creating a new user** via `POST /users` endpoint.
  2. **Validating the user's `id`** is numeric.
  3. **Ensuring the user creation response status is 201 (Created)**.
  4. **Generating a unique email address** using a dynamic pre-request script.
  5. **Validating the `status` field** of the first user returned by `GET /users` is either `"active"` or `"inactive"`.

## Project Structure
  QA-Engineer-API-Assessment---Faizan-Shaikh
  ├── README.md
  └── QA Engineer API Assessment - [Faizan Shaikh].postman_collection.json

## Test Scenarios

  1. Create User (POST /users)
    --Dynamically generates a unique email address.
    -- Sends a request with required fields: `name`, `gender`, `email`, `status`.
    -- Asserts that:
      - Response status is `201 Created`
      - Returned `id` is a number
  
  2. Get Users (GET /users)
    - Fetches the list of users.
    - Asserts that:
      - At least one user exists.
      - The `status` of the first user is `"active"` or `"inactive"`.
     
## Authorization
  - Token Type: Bearer Token
  - How to Get Token: Visit GoRest Access Token Page to generate your personal access token.
  - Set Token in Collection under Auth tab

 
## How to Run the Collection
  -- Import the Collection into Postman:
    - File -> Import -> QA Engineer API Assessment - [Faizan Shaikh].postman_collection.json
    - Run Collection: Open the Collection Runner
    - After passing token in Auth under Collections
    - Click Run

## Requirements
  - Postman (latest version)
  - Internet access to hit public API at https://gorest.co.in

Author
Faizan Shaikh
