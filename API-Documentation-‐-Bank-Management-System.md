**Introduction** : The Bank management System allows user to perform various banking operation like managing accounts, fund transfer, balance checking & other transactions. This post will provide detail explanation of each end point which I used in this application Like
* parameters
* Request
* Response & status code
* Authentication.

**Authentication :** The API endpoints require JWT token authentication. Users must obtain a valid access token and include it in the "Authorization" header with the "Bearer" scheme to access protected endpoints.

**Base URL :** `http://Localhost:8081`

## 1. User Endpoints
1.1 **Register User**
- EndPoint : api/users/register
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

1.2 **Get User Details**
- Endpoint: /api/xyz/user
- Method: GET
- Authorization: Bearer Token
- Description: Retrieves details of the authenticated user.
- Response:
  - Status Code: 200 OK
  - Body: User details object.
Possible Status Codes:
- 200 OK: The user details were successfully retrieved.
- 401 Unauthorized: The user is not authenticated. Please ensure you include a valid bearer token in the request header.
- 404 Not Found: The user's account was not found.