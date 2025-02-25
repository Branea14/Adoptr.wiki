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
    * Route path: /api/users/:userId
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
    "errors": {
        "message": "Unauthorized"
    }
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


## **PETS**

### **Get all Pets created by the Current User**

Returns all the pets created by the current user.



* Require Authentication: true
* Request
    * Method: GET
    * Route path: /api/pets/current
    * Body: none
* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:
```
{
  "Pets": [
    {
    "id": 1,
    "name": "Buddy",
    "sellerId": 1,
    "description": "A friendly golden retriever looking for a loving home.",
    "breed": "Golden Retriever",
    "geohash": "abcd1234",
    "latitude": 38.8951,
    "longitude": -77.0364,
    "age": "young",
    "sex": "male",
    "size": "large",
    "household": {},
    "vaccinated": true,
    "color": "golden",
    "careAndBehavior": {},
    "ownerSurrender": false,
    "daysOnAdoptr": 15,
    "adoptionStatus": "Available",
    "loveLanguage": "play",
    "lifestyle": "active",
    "createdAt": "2024-01-01T12:00:00Z",
    "updatedAt": "2024-01-01T12:00:00Z",
    "previewImage": "image url"
    }
  ]
}
```

### **Get details of a Pet by id**

Returns the details of a pet specified by its id.



* Require Authentication: false
* Request
    * Method: GET
    * Route path: /api/pets/:id?nearby=true
    * Body: none
* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:

```
{
    "id": 1,
    "name": "Buddy",
    "sellerId": 1,
    "description": "A friendly golden retriever looking for a loving home.",
    "breed": "Golden Retriever",
    "geohash": "abcd1234",
    "latitude": 38.8951,
    "longitude": -77.0364,
    "age": "young",
    "sex": "male",
    "size": "large",
    "household": {},
    "vaccinated": true,
    "color": "golden",
    "careAndBehavior": {},
    "ownerSurrender": false,
    "daysOnAdoptr": 15,
    "adoptionStatus": "Available",
    "loveLanguage": "play",
    "lifestyle": "active",
    "createdAt": "2024-01-01T12:00:00Z",
    "updatedAt": "2024-01-01T12:00:00Z",
    "PetImages": [
      {
        "id": 1,
        "url": "image url",
        "preview": true
      },
      {
        "id": 2,
        "url": "image url",
        "preview": false
      }
    ],
}
```

* Error response: Couldn't find a Pet with the specified id
    * Status Code: 404
    * Headers:
        * Content-Type: application/json
    * Body:

```
{
  "message": "Pet couldn't be found"
}
```

### **Create a Pet Listing**

Creates and returns a new pet listing.

* Require Authentication: true
* Require proper authorization: Pet must belong to the current user
* Request
    * Method: POST
    * Route path: /api/pets
    * Headers:
        * Content-Type: application/json
    * Body:

```
{
  "name": "Buddy",
  "description": "A friendly golden retriever looking for a loving home.",
  "breed": "Golden Retriever",
  "geohash": "abcd5678",
  "latitude": 40.7128,
  "longitude": -74.0060,
  "age": "young",
  "sex": "male",
  "size": "large",
  "household": {},
  "vaccinated": true,
  "color": "golden",
  "careAndBehavior": {},
  "ownerSurrender": false,
  "adoptionStatus": "Available",
  "loveLanguage": "play",
  "lifestyle": "active"
}
```
    
* Successful Response
    * Status Code: 201
    * Headers:
        * Content-Type: application/json
    * Body:
 
```
{
  "id": 1,
  "sellerId": 1,
  "name": "Buddy",
  "description": "A friendly golden retriever looking for a loving home.",
  "breed": "Golden Retriever",
  "geohash": "abcd5678",
  "latitude": 40.7128,
  "longitude": -74.0060,
  "createdAt": "2024-01-01T12:00:00Z",
  "updatedAt": "2024-01-01T12:00:00Z"
}
```

    
* Error Response: Body validation errors
    * Status Code: 400
    * Headers:
        * Content-Type: application/json
    * Body:
 
```
{
  "message": "Bad Request",
  "errors": {
    "name": "Name is required",
    "description": "Description is required",
    "age": "Invalid age value",
    "size": "Invalid size value",
    "adoptionStatus": "Invalid adoption status"
  }
}
```

* Error Response: Unauthorized User
    * Requires the current user to be the pet's owner
    * Status Code: 403
    * Headers:
        * Content-Type: application/json
    * Body:
 
```
{
  "message": "Forbidden"
}
```




### **Edit a Pet Listing**

Updates and returns an existing pet listing.

* Require Authentication: true
* Require proper authorization: Pet must belong to the current user
* Request
    * Method: PUT
    * Route path: /api/pets/:id
    * Headers:
        * Content-Type: application/json
    * Body:

```
{
  "name": "Updated Buddy",
  "description": "An updated description of Buddy.",
  "age": "adult",
  "size": "large",
  "adoptionStatus": "Pending Adoption"
}
```

* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:

```
{
  "id": 1,
  "name": "Updated Buddy",
  "description": "An updated description of Buddy.",
  "age": "adult",
  "size": "large",
  "adoptionStatus": "Pending Adoption",
  "updatedAt": "2024-01-02T12:00:00Z"
    }
```
    
* Error Response: Body validation errors
    * Status Code: 400
    * Headers:
        * Content-Type: application/json
    * Body:
 
```
{
  "message": "Bad Request", 
  "errors": {
    "name": "Name must be less than 50 characters",
    "description": "Description is required",
    "age": "Invalid age value",
    "size": "Invalid size value",
    "adoptionStatus": "Invalid adoption status"
  }
}
```


* Error response: Couldn't find a Pet with the specified id
    * Status Code: 404
    * Headers:
        * Content-Type: application/json
    * Body:
```
{
  "message": "Pet couldn't be found"
}

```

* Error Response: Unauthorized User
    * Requires the current user to be the pet's owner
    * Status Code: 403
    * Headers:
        * Content-Type: application/json
    * Body:
 
```
{
  "message": "Forbidden"
}
```


### **Delete a Pet Listing**

Deletes an existing pet listing.

* Require Authentication: true
* Require proper authorization: Pet must belong to the current user
* Request
    * Method: DELETE
    * Route path: /api/pets/:id
    * Body: none
* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:

```
{
  "message": "Successfully deleted"
}
```

* Error response: Couldn't find a Pet with the specified id
    * Status Code: 404
    * Headers:
        * Content-Type: application/json
    * Body:

```
{
  "message": "Pet couldn't be found"
}
```

* Error Response: Unauthorized User
    * Requires the current user to be the pet's owner
    * Status Code: 403
    * Headers:
        * Content-Type: application/json
    * Body:
 
```
{
  "message": "Forbidden"
}
```
### **Update a Pet's Adoption Status**

Allows the pet's owners to manually update its adoption status
* Require Authentication: true
* Require proper authorization: Pet must belong to the current user
* Request
    * Method: PUT
    * Route path: /api/pets/:id/adoptionStatus
    * Body: none
* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:

```
{
  "id": 1,
  "adoptionStatus": "Pending Adoption",
  "updatedAt": "2024-01-02T12:00:00Z"}
```
* Error Response: Unauthorized User
    * Requires the current user to be the pet's owner
    * Status Code: 403
    * Headers:
        * Content-Type: application/json
    * Body:
 
```
{
  "message": "Forbidden"
}
```

* Error response: Couldn't find a Pet with the specified id
    * Status Code: 404
    * Headers:
        * Content-Type: application/json
    * Body:

```
{
  "message": "Pet couldn't be found"
}
```

## **MATCHES**

### **Get all Approved Matches**

Returns all the approved matches of the current user.



* Require Authentication: true
* Request
    * Method: GET
    * Route path: /api/matches/approved
    * Body: none
* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:
```
{
  "Matches": [
    {
    "id": 1,
    "userId1": 1,
    "userId2": 5,
    "petId": 5,
    "status": "APPROVED",
    "createdAt": "2024-01-01T12:00:00Z",
    "updatedAt": "2024-01-01T12:00:00Z",
    }
  ]
}
```

### **Creating a Match**

Creates a match with another user, setting status to REQUESTED.



* Require Authentication: true
* Request
    * Method: POST
    * Route path: /api/matches
    * Body: 
```
{
  "userId2": 5,
  "petId": 6
}
```
* Successful Response
    * Status Code: 201
    * Headers:
        * Content-Type: application/json
    * Body:
```
{
    "id": 1,
    "userId1": 1,
    "userId2": 5,
    "petId": 5,
    "status": "APPROVED",
    "createdAt": "2024-01-01T12:00:00Z",
    "updatedAt": "2024-01-01T12:00:00Z",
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
        "userId2": "User Id 2 is required",
        "petId": "Pet Id is required",
    }
}
```

### **Edit a Match**

Updates and return an existing match

* Require Authentication: true
* Require proper authorization: Match must belong to the current user
* Request
    * Method: PATCH
    * Route path: /api/matches/:id
    * Headers:
        * Content-Type: application/json
    * Body:

```
{
  "status": "REQUESTED",
}
```

* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:

```
{
  "id": 1,
  "userID1": 1,
  "userId2": 5",
  "petId": 6,
  "status": "REQUESTED",
  "updatedAt": "2024-01-02T12:00:00Z"
    }
```
    
* Error Response: Body validation errors
    * Status Code: 400
    * Headers:
        * Content-Type: application/json
    * Body:
 
```
{
  "message": "Bad Request", 
  "errors": {
    "status": "Status is required",
  }
}
```


* Error response: Couldn't find a Match with the specified id
    * Status Code: 404
    * Headers:
        * Content-Type: application/json
    * Body:
```
{
  "message": "Match couldn't be found"
}

```

### **Delete a Match**

Deletes an existing match.

* Require Authentication: true
* Require proper authorization: Match must belong to the current user
* Request
    * Method: DELETE
    * Route path: /api/matches/:id
    * Body: none
* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:

```
{
  "message": "Successfully deleted"
}
```

* Error response: Couldn't find a Match with the specified id
    * Status Code: 404
    * Headers:
        * Content-Type: application/json
    * Body:

```
{
  "message": "Match couldn't be found"
}
```



## **REVIEWS**


### **Get all Reviews of the Current User**

Returns all the reviews written by the current user.



* Require Authentication: true
* Request
    * Method: GET
    * Route path: /api/reviews/current
    * Body: none
* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "Reviews": [
    {
      "id": 1,
      "petId": 1,
      "reviewerId": 1,
      "review": "Great match process!",
      "stars": 5,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36" ,
    }
  ]
}
```



### **Get all Reviews of Pet Owner**

Returns all the reviews that belong to a pet owner specified by id.



* Require Authentication: false
* Request
    * Method: GET
    * Route path: /api/reviews/owners/:ownerId
    * Body: none
* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "Reviews": [
    {
      "id": 1,
      "petId": 1,
      "reviewerId": 1,
      "review": "Awesome product! Will buy again!",
      "stars": 5,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36" ,
      "User": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith"
      },
    }
  ]
}
```



* Error response: Couldn't find a Owner with the specified id
    * Status Code: 404
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "Owner couldn't be found"
}
```



### **Create a Review for a Pet Owner**

Create and return a new review for a pet.



* Require Authentication: true
* Request
    * Method: POST
    * Route path: /api/reviews/owners/:ownerId
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "review": "Awesome experience!",
  "stars": 5,
}
```



* Successful Response
    * Status Code: 201
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "id": 1,
  "petId": 1,
  "reviewerId": 1,
  "review": "Awesome product! Will buy again!",
  "stars": 5
}
```



* Error Response: Body validation errors
    * Status Code: 400
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "Bad Request", 
  "errors": {
    "review": "Review text is required",
    "stars": "Stars must be an integer from 1 to 5",
  }
}
```



* Error response: Couldn't find an Owner with the specified id
    * Status Code: 404
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "Owner couldn't be found"
}
```



* Error response: Review from the current user already exists for the Pet and Pet Owner
    * Status Code: 500
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "User already has a review for this Pet Owner with the same Pet"
}
```


### **Edit a Review**

Update and return an existing review.



* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
    * Method: PATCH
    * Route path: /api/reviews/:id
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "review": "Updated review text!",
  "stars": 5,
}
```



* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "id": 1,
  "petId": 1,
  "reviewerId": 1,
  "review": "Awesome product! Will buy again!",
  "stars": 5,
  "createdAt": "2021-11-19 20:39:36",
  "updatedAt": "2021-11-20 10:06:40"
}
```



    
* Error Response: Body validation errors
    * Status Code: 400
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "Bad Request", 
  "errors": {
    "review": "Review text is required",
    "stars": "Stars must be an integer from 1 to 5",
  }
}
```



* Error response: Couldn't find a Review with the specified id
    * Status Code: 404
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "Review couldn't be found"
}
```



### **Delete a Review**

Delete an existing review.



* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
    * Method: DELETE
    * Route path: /api/reviews/:id
    * Body: none
* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "Successfully deleted"
}

```



* Error response: Couldn't find a Review with the specified id
    * Status Code: 404
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "Review couldn't be found"
}
```



## **PET IMAGES**
### **Add an Image to a Pet Listing**

Create and return a new image for a pet listing specified by id.

* Require Authentication: true
* Require proper authorization: Pet must belong to the current user
* Request
    * Method: POST
    * Route path: /api/pets/:id/petImages
    * Headers:
        * Content-Type: application/json
    * Body:

```
{
  "url": "image url",
  "preview": true
}
```

* Successful Response
    * Status Code: 201
    * Headers:
        * Content-Type: application/json
    * Body:

```
{
  "id": 1,
  "url": "image url",
  "preview": true
}
```

* Error response: Couldn't find a Pet with the specified id
    * Status Code: 404
    * Headers:
        * Content-Type: application/json
    * Body:
 
```
{
  "message": "Pet couldn't be found"
}
```



* Error response: Cannot add any more images because there is a maximum of 5 images per resource
    * Status Code: 403
    * Headers:
        * Content-Type: application/json
    * Body:

```
{
  "message": "Maximum number of images for this resource was reached"
}
```


### **Delete a Pet Image**

Delete an existing image for a Pet Listing.



* Require Authentication: true
* Require proper authorization: Pet listing must belong to the current user
* Request
    * Method: DELETE
    * Route path: /api/pets/:petId/:imageId
    * Body: none
* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "Successfully deleted"
}

```



     
* Error response: Couldn't find a Pet Image with the specified id
    * Status Code: 404
    * Headers:
        * Content-Type: application/json

Body: 
```
{
  "message": "Pet Image couldn't be found"
}
```

## **CHAT HISTORY**

### **Get All Conversations**

Retrieves a list of all conversations involving current user

* Require Authentication: true
* Request
    * Method: GET
    * Route path: /api/chats/conversations
    * Body: none
* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:
```
{
  "conversations": [
    {
      "receiverId": 2,
      "latestMessage": "Hey, I'm interested in adopting!",
      "updatedAt": "2024-02-20T12:01:00Z"
    },
    {
      "receiverId": 3,
      "latestMessage": "Thanks for the update!",
      "updatedAt": "2024-02-19T15:30:00Z"
    }
  ]
}
```

### **Get Chat History Between Two Users**

Retrieves conversation history between two users for a specified pet


* Require Authentication: true
* Request
    * Method: GET
    * Route path: /api/chats/:receiverId
    * Query Params: ?petId=<petId> (filters out chats for specified pet)
    * Body: none
* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:
```
{
  "chats": [
    {
      "id": 1,
      "senderId": 1,
      "receiverId": 2,
      "petId": 6,
      "content": "Hey, I'm interested in adopting!",
      "status": "READ",
      "createdAt": "2024-02-20T12:00:00Z",
      "updatedAt": "2024-02-20T12:01:00Z"
    }
  ]
}
```

### **Store a Message (Logging Purposes)**

Stores a chat message in database

* Require Authentication: true
* Request
    * Method: POST
    * Route path: /api/chats/log
    * Headers:
        * Content-Type: application/json
    * Body:
```
{
      "senderId": 1,
      "receiverId": 2,
      "petId": 6,
      "content": "Hey, I'm interested in adopting!",
      "status": "SENT",
}
```



* Successful Response
    * Status Code: 201
    * Headers:
        * Content-Type: application/json
    * Body:
```
{
      "id": 1,
      "senderId": 1,
      "receiverId": 2,
      "petId": 6,
      "content": "Hey, I'm interested in adopting!",
      "status": "READ",
      "createdAt": "2024-02-20T12:00:00Z",
      "updatedAt": "2024-02-20T12:01:00Z"
}
```

### **Mark Messages as Read**

Updates the status of message from SENT or DELIVERED to READ when a user views the chat. 

* Require Authentication: true
* Request
    * Method: PATCH
    * Route path: /api/chats/:id/read
    * Headers:
        * Content-Type: application/json
    * Body:
```
{
      "status": "READ"
}
```
* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:
```
{
      "id": 1,
      "status": "READ",
      "updatedAt": "2024-02-20T12:01:00Z"
}
```

### **Delete Chat History**

Deletes a conversation between two users.

* Require Authentication: true
* Require proper authorization: Chat must belong to the current user
* Request
    * Method: DELETE
    * Route path: /api/chats/conversations/:receiverId
    * Body: none
* Successful Response
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:

```
{
  "message": "Successfully deleted"
}
```
    
