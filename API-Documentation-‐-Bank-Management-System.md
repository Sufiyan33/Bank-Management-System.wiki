**Introduction** : The Bank management System allows user to perform various banking operation like managing accounts, fund transfer, balance checking & other transactions. This post will provide detail explanation of each end point which I used in this application Like
* parameters
* Request
* Response & status code
* Authentication.

**Authentication :** The API endpoints require JWT token authentication. Users must obtain a valid access token and include it in the "Authorization" header with the "Bearer" scheme to access protected endpoints.

**Base URL :** `http://Localhost:8081`

## 1. User Endpoints
- 1.1 **Register User**
- EndPoint : api/users/register
- Method : `POST`
- Request Body : 
  ```json
{
    "name": "Abcd",
    "password": "secretpassword",
    "email": "abcs@gmail.com",
    "address": "1st Street",
    "phone_number": "134566690"
}
```