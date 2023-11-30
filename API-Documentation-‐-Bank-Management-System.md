**Introduction** : The Bank management System allows user to perform various banking operation like managing accounts, fund transfer, balance checking & other transactions. This post will provide detail explanation of each end point which I used in this application Like
* parameters
* Request
* Response & status code
* Authentication.

**Authentication :** The API endpoints require JWT token authentication. Users must obtain a valid access token and include it in the "Authorization" header with the "Bearer" scheme to access protected endpoints.

**Base URL :** `http://Localhost:8081`

## 1. User Endpoints
### 1.1 Register User
- EndPoint : `api/users/register`
- Method : `POST`
- Request Body : 
```
{
    "name": "Abcd",
    "password": "secretpassword",
    "email": "abcs@gmail.com",
    "address": "1st Street",
    "phone_number": "134566690"
}
```
- Description: Registers a new user with the provided details.
- Response : 
  - Status code : 200 Ok
  - Body : 
```
{
    "name": "abcd",
    "email": "abcs@gmail.com",
    "accountNumber": "236480",
    "IFSC_code": "[IFSC_CODE]",
    "branch": "[BRANCH]",
    "account_type": "[ACCOUNT_TYPE]"
}
```
Possible Status Codes :
- 200 OK: The user was successfully registered.
- 400 Bad Request: The request body is missing or invalid.
- 404 Not Found: The user's account was not found.

### 1.2 Get User Details
- Endpoint: `/api/xyz/user`
- Method: `GET`
- Authorization: Bearer Token
- Description: Retrieves details of the authenticated user.
- Response:
  - Status Code: 200 OK
  - Body: User details object.
Possible Status Codes:
- 200 OK: The user details were successfully retrieved.
- 401 Unauthorized: The user is not authenticated. Please ensure you include a valid bearer token in the request header.
- 404 Not Found: The user's account was not found.

### 1.3 Login
- Endpoint: `/api/users/login`
- Method: `POST`
- Request Body :
```
{
    "accountNumber": "236480",
    "password": "secretpassword"
}
```
- Description: Logs in the user with the provided account number and password.
- Response :
  - Status Code : 200 OK
  - Body :
```
{
    "token": "[JWT_TOKEN]"
}
```

Possible Status Codes :
- 200 OK: The login was successful, and a JWT token is provided in the response body.
- 400 Bad Request: The request body is missing or invalid.
- 401 Unauthorized: The provided account number or password is incorrect.
- 404 Not Found: The user's account was not found.

## 2. Account Endpoints
### 2.1. Check PIN Created
- Endpoint: `/api/account/pin/check`
- Method: `GET`
- Authorization: Bearer Token
- Response Body: None
- Description: Checks if a PIN has been created for the user's account.
- Response:
  - Status Code: 200 OK

### 2.2. Create PIN
- Endpoint: `/api/account/pin/create`
- Method: `POST`
- Authorization: Bearer Token
- Description: Creates a new PIN for the user's account.
- Response:
  - Status Code: 200 OK
- Possible Status Codes:
  - 200 OK: The PIN was successfully created.
  - 400 Bad Request: The request body is missing or invalid.
  - 401 Unauthorized: The user is not authenticated or the provided password is incorrect. Please ensure you include a valid bearer           token in the request header.
  - 404 Not Found: The user's account was not found.

### 2.3 Update PIN
- Endpoint: `/api/account/pin/update`
- Method: `GET`
- Authorization: Bearer Token
- Description: Updates the existing PIN for the user's account.
- Response:
  - Status Code: 200 OK
- Possible Status Codes:
  - 200 OK: The PIN was successfully updated.
  - 400 Bad Request: The request body is missing or invalid.
  - 401 Unauthorized: The user is not authenticated, the provided password is incorrect, or the old PIN is incorrect. Please ensure you include a valid bearer token in the request header.
  - 404 Not Found: The user's account was not found.

### 2.4 Withdraw
- Endpoint: `/api/account/withdraw`
- Method: `POST`
- Authorization: Bearer Token
- Description: Withdraws the specified amount from the user's account.
- Response:
  - Status Code: 200 OK
- Possible Status Codes:
  - 200 OK: The cash withdrawal was successful.
  - 400 Bad Request: The request body is missing or invalid, or the account does not have sufficient balance.
  - 401 Unauthorized: The user is not authenticated or the provided PIN is incorrect. Please ensure you include a valid bearer token in the request header.
  - 404 Not Found: The user's account was not found.

### 2.5 Deposit
- Endpoint: `/api/account/deposit`
- Method: `POST`
- Authorization: Bearer Token
- Description: Deposits the specified amount into the user's account.
- Response:
  - Status Code: 200 OK
- Possible Status Codes:
  - 200 OK: The cash deposit was successful.
  - 400 Bad Request: The request body is missing or invalid.
  - 401 Unauthorized: The user is not authenticated or the provided PIN is incorrect. Please ensure you include a valid bearer token in the request header.
  - 404 Not Found: The user's account was not found.

### 2.6 Fund Transfer
- Endpoint: `/api/account/fund-transfer`
- Method: `POST`
- Authorization: Bearer Token
- Description: Transfers the specified amount to another user's account.
- Request Body:
```
{
    "amount": 10.0,
    "pin": "4321",
    "targetAccountNumber": "556704"
}
```
- Response:
  - Status Code: 200 OK
- Possible Status Codes:
  - 200 OK: The fund transfer was successful.
  - 400 Bad Request: The request body is missing or invalid, or the account does not have sufficient balance.
  - 401 Unauthorized: The user is not authenticated or the provided PIN is incorrect. Please ensure you include a valid bearer token in the request header.
  - 404 Not Found: The user's source or target account was not found.

### 2.7 Transactions
- Endpoint: `/api/account/transactions`
- Method: `GET`
- Authorization: Bearer Token
- Description: Retrieves the list of transactions for the user's account.
- Response:
  - Status Code: 200 OK
  - Body: List of transaction objects.
- Possible Status Codes:
  - 200 OK: The list of transactions was successfully retrieved.
  - 401 Unauthorized: The user is not authenticated. Please ensure you include a valid bearer token in the request header.

### 2.8 Account Details
- Endpoint: `/api/dashboard/account`
- Method: `GET`
- Authorization: Bearer Token
- Description: Retrieves details of the user's account.
- Response:
  - Status Code: 200 OK
  - Body: Account details object..
- Possible Status Codes:
  - 200 OK: The account details were successfully retrieved.
  - 401 Unauthorized: The user is not authenticated.

## 3 Error Handling : 
**Introduction :** The API implements global exception handling for the following scenarios:

- **NotFoundException :** Returns 404 Not Found with an error message.
- **UnauthorizedException :** Returns 401 Unauthorized with an error message.
- **InsufficientBalanceException :** Returns 400 Bad Request with an error message.
