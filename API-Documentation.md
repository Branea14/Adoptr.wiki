## **USER AUTHENTICATION/AUTHORIZATION**


### **All endpoints that Require Authentication**

All endpoints that require a current user to be logged in.


* Request: These endpoints require a current user to be logged in (authentication).
* Error Response:
    * Status Code: 401
    * Headers:
        * Content-Type: application/json
    * Body:
```
{
    "message": "Authentication required"
}
```

### **All endpoints that Require Proper Authorization**

These endpoints require authentication and the current user does not have the correct role(s) or permission(s).

* Error Response: 
    * Status Code: 403
    * Headers:
        * Content-Type: application/json
    * Body:
```
{
    "message": "Forbidden"
}
```

### **Get the Current User**

Returns information about the currently logged user.

* Require Authentication: true
* Request
    * Method: GET
    * Route path: /api/current
    * Body: none
* Successful Response (Logged-In User)
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:
```
{
  "user": {
    "id": 1,
    "firstName": "John",
    "lastName": "Smith",
    "username": "Smith_John",
    "email": "john.smith@gmail.com",
    "household": {},
    "petExperience": "current",
    "yard": true,
    "idealAge": "young",
    "idealSex": "male",
    "idealSize": "medium",
    "lifestyle": "active",
    "careAndBehavior": {},
    "idealBreed": "Labrador",
    "geohash": "abcd1234",
    "latitude": 38.8951,
    "longitude": -77.0364,
    "createdAt": "2024-01-01T12:00:00Z",
    "updatedAt": "2024-01-01T12:00:00Z"
  }
}
```

* Successful Response (No Logged-In User)
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:
 
```
{
  "user": null
}
```

### **Log In a User**

Authenticates a user with valid credentials and returns user data. 

* Require Authentication: false
* Request
    * Method: POST
    * Route path: /api/auth/login
    * Headers:
        * Content-Type: application/json
    * Body:
```
{
  "credential": "demo@aa.io",
  "password": "password"
}
```



* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:

```
{
  "user": {
    "id": 1,
    "firstName": "John",
    "lastName": "Smith", 
    "username": "Smith_John",
    "email": "john.smith@gmail.com",
  }
}
```



* Error Response: Invalid credentials
    * Status Code: 401
    * Headers:
        * Content-Type: application/json
    * Body:

```
{
  "message": "Invalid credentials",
}
```



* Error response: Body validation errors
    * Status Code: 400
    * Headers:
        * Content-Type: application/json
    * Body:

```
{
    "message": "Bad Request",
    "errors": {
        "credential": "Email or username is required",
        "password": "Password is required",
    }
}
```



### **Sign Up a User**

Creates a new user, logs them in, and returns user data.



* Require Authentication: false
* Request
    * Method: POST
    * Route path: /api/auth/signup
    * Headers:
        * Content-Type: application/json
    * Body:

```
{
  "firstName": "John",
  "lastName": "Smith",
  "email": "john.smith@gmail.com",
  "username": "JohnSmith",
  "password": "secret password",
  "household": {},
  "petExperience": "firstTime",
  "yard": false,
  "idealAge": "noPreference",
  "idealSex": "noPreference",
  "idealSize": "medium",
  "lifestyle": "laidback",
  "careAndBehavior": {},
  "idealBreed": "Golden Retriever",
  "geohash": "abcd5678",
  "latitude": 40.7128,
  "longitude": -74.0060
}
```



* Successful Response
    * Status Code: 201
    * Headers:
        * Content-Type: application/json
    * Body:

```
{
  "user": {
    "id": 1,
    "firstName": "John",
    "lastName": "Smith",
    "email": "john.smith@gmail.com",
    "username": "JohnSmith"
  }
}
```



* Error response: User Already Exists
    * Status Code: 500
    * Headers:
        * Content-Type: application/json
    * Body:

```
{
    "message": "User already exists",
    "errors": {
        "email": "User with that email already exists"
        "username": "User with that username already exists"
    }
}
```



* Error response: Body validation errors
    * Status Code: 400
    * Headers:
        * Content-Type: application/json
    * Body:

```
{
    "message": "Bad Request",
    "errors": {
        "email": "Invalid email"
        "username": "username is required"
        "firstName": "First Name is required"
        "lastName": "Last name is required"
        "petExperience": "Pet experience field is required"
        "yard": "Yard field is required"
    }
}
```
