# API Routes

## User Authentication and Authorization

### Authentication

All endpoints that require a logged-in user.

- Request: endpoints that require authentication
- Error Response: Require authentication

  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:

```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
```

### Authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

- Request: endpoints that require proper authorization
- Error Response:

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
```

### Get the current logged in user

Returns the information about the current user that is logged in.

- Require Authentication: true
- Request

  - Method: Get
  - URL: /api/session
  - Body: none

- Successful Response when there is a logged in user

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

````json
    {
   "user": {
        "id": 1,
         "firstName":"John",
         "lastName":"O'Donnell",
         "userName":"lvcky",
         "email":"example@example.com",
         "password":"password",
        "createdAt": "datetime",
        "updatedAt": "datetime"
      }
    }

````

### Log in a user

Logs in a current user with valid email address and returns the current user's information.

- Require Authentication: false
- Request

  - Method:POST
  - URL: /api/session
  - Headers:

    - Content-Type: application/json

  - Body:

```json
    {
      "credential": "example@example.com",
      "password": "password"
    }
```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

```json
    {
      "user": {
        "id": 1,
         "firstName":"John",
         "lastName":"O'Donnell",
         "userName":"lvcky",
         "email":"example@example.com",
         "password":"password",
        "createdAt": "datetime",
        "updatedAt": "datetime"
      }
    }
```

- Error Response: Invalid email
- Status Code: 401

  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Invalid email",
      "statusCode": 401
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": ["Email is required", "Password is required"]
    }
    ```

### Sign up a user

Creates a new user, logs them in as the current user, and returns the current
user's information.

- Require Authentication: false
- Request

  - Method: Post
  - URL: /api/users
  - Headers:
    - Content-Type: application/json
  - Body:

```json
    {
      "firstName":"John",
      "lastName":"O'Donnell",
      "userName":"lvcky",
      "email":"example@example.com",
      "password":"password"
    }
```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

```json
    {
      "user": {
        "id": 1,
         "firstName":"John",
         "lastName":"O'Donnell",
         "userName":"lvcky",
         "email":"example@example.com",
         "password":"password",
        "createdAt": "datetime",
        "updatedAt": "datetime"
      }
    }
```

- Error response: User already exists with the specified email

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": ["User with that email already exists"]
    }
```

- Error response: User already exists with the specified username

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": ["User with that username already exists"]
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": ["Invalid email", "Username is required", "Email is required"]
    }
    ```

### Logs out a user

- Require Authentication: true
- Request

  - Method: Delete
  - URL: /api/session
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

```json
    {
      "message": "User logged out"
    }
```



# REVIEWS
## Get all Reviews for a brewery
### Method: GET
- requires authentication: false
- URL: /api/breweries/:breweryId/reviews
- Body: none

- Successful Response
   - Status: 200
   - Headers: application/json
   -Body:
```json
{ 
 "reviews":
   [{
      "id":1,
      "ownerId":1
      "breweryId":1
      "rating":3,
      "description": "this place is great!",
      "createdAt":11-11-2021,
      "updatedAt":11-11-2021},
   {
      "id":2,
      "ownerId":1
      "breweryId":1
      "rating":3,
      "description": "this place is great!",
      "createdAt":11-11-2021,
      "updatedAt":11-11-2021
   }

   ]
}
```
- Error
   - Status:404
   - Headers:
       - Content-Type:application/json
   -Body:
```json
{
   "message": "No reviews exist"
}
```



## Get a Specific Review
### Method: GET
- requires authentication: false
- URL: /api/reviews/:reviewId
- Successful Response
   - Status: 200
   - Headers: application/json
   - Request Body: none
- Response Body
```json
{
      "id":1,
      "ownerId":1
      "breweryId":1
      "rating":3,
      "description": "this place is great!",
      "createdAt":11-11-2021,
      "updatedAt":11-11-2021
}
```
- Error
   - Status:404
```json
{
   "message":"Review does not exist"
}
```


## Create a Review
### Method: POST
- requires authentication: true
- URL /api/breweries/:breweryId/reviews
- Successful Response
   - Status: 200
   - Headers: application/json
   - Request Body:
```json
   {
       "rating":4,
      "description": "this place is okay"
   }
```
   - Response Body: 
```json
{
      "id":1,
      "ownerId":1
      "breweryId":1
      "rating":4,
      "description": "this place is okay",
      "createdAt":11-11-2021,
      "updatedAt":11-11-2021
}
```
- Error User Not logged in
   - status: 403
```json
   {
   "message":"You must be logged in to complete this action"
   }
```
- Error Attempted to post review to non-existent brewery
   - Status: 404
```json
{
   "message":"Brewery does not exist"
}
```

## Edit Review Specified by ID
### Method: PUT
- requires authentication: true
- URL: /api/reviews/:reviewId
- Successful Response
   - Status: 200
   - Headers: application/json
   -Request Body:
```json
   {
       "rating":4,
      "description": "this place is great"
   }
```
   - Response Body: 
```json
{
      "id":1,
      "ownerId":1
      "breweryId":1
      "rating":4,
      "description": "this place is great",
      "createdAt":11-11-2021,
      "updatedAt":11-11-2021
}
```
- Error User Not logged in
   - status: 403
```json
   {
   "message":"You must be logged in to complete this action"
   }
```
- Error Attempted to edit review to non-existent brewery
   - Status: 404
```json
{
   "message":"Brewery does not exist"
}
```

## Delete Review Specified By ID
### Method:  DELETE
- requires authentication: true
- URL: /api/reviews/:reviewId
- Successful Response
   - Status: 200
   - Headers: application/json
   -Request Body: none
   -Response Body:
```json
{
   "message":"successfully deleted"
}
```
- Error User Not logged in
   - status: 403
```json
   {
   "message":"You must be logged in to complete this action"
   }
```
- Error Attempted to delete review to non-existent brewery
   - Status: 404
```json
{
   "message":"Brewery does not exist"
}
```

# Breweries
## Get all Breweries
### Method: GET
- requires authentication: false
- URL: /api/breweries
- Successful Response
   - Status: 200
   - Headers: application/json
   -Request Body: none
- IMPORTANT Note: ratings is an aggregate of sum of reviews.rating/reviews.rating.length
- Response Body:
```json
{
   "breweries":[{
      "id":1,
      "ownerId":1,
      "name":"Earth Rider",
      "description":"Wisconsin's Best",
      "addressLineOne":"111 example rd",
      "state":"Minnesota",
      "zip":"55811",
      "country":"United States",
      "rating":4,
      "lat":-77.777,
      "lng":77.777,
      "createdAt":11-11-2021,
      "updatedAt":11-11-2021,
      "reviews":[{
         "id":1,
         "ownerId":1
         "breweryId":1
         "rating":3,
         "description": "this place is great!",
         "createdAt":11-11-2021,
         "updatedAt":11-11-2021},
      {
         "id":2,
         "ownerId":1
         "breweryId":1
         "rating":3,
         "description": "this place is great!",
         "createdAt":11-11-2021,
         "updatedAt":11-11-2021
      }]
   },{
      "id":2,
      "ownerId":1,
      "name":"Earth Rider",
      "description":"Wisconsin's Best",
      "addressLineOne":"111 example rd",
      "zip":"55811",
      "state":"Minnestota",
      "country":"United States",
      "rating":4,
      "lat":-77.777,
      "lng":77.777,
      "createdAt":11-11-2021,
      "updatedAt":11-11-2021,
            "reviews":[{
         "id":3,
         "ownerId":1,
         "breweryId":2,
         "rating":3,
         "description": "this place is great!",
         "createdAt":11-11-2021,
         "updatedAt":11-11-2021},
      {
         "id":4,
         "ownerId":1,
         "breweryId":2,
         "rating":3,
         "description": "this place is great!",
         "createdAt":11-11-2021,
         "updatedAt":11-11-2021
      }]
   },
]
}
```


## Get a Specific Brewery
### Method: GET
- requires authentication: false
- URL: /api/breweries/:breweryId
- Successful Response
   - Status: 200
   - Headers: application/json
   -Request Body:none
- Response:
```json
{
      "id":2,
      "ownerId":1,
      "name":"Earth Rider",
      "description":"Wisconsin's Best",
      "addressLineOne":"111 example rd",
      "zip":"55811",
      "state":"Minnestota",
      "country":"United States",
      "rating":4,
      "lat":-77.777,
      "lng":77.777,
      "createdAt":11-11-2021,
      "updatedAt":11-11-2021,
      "reviews":[{
         "id":3,
         "ownerId":1
         "breweryId":2,
         "rating":3,
         "description": "this place is great!",
         "createdAt":11-11-2021,
         "updatedAt":11-11-2021},
      {
         "id":4,
         "ownerId":1
         "breweryId":2,
         "rating":3,
         "description": "this place is great!",
         "createdAt":11-11-2021,
         "updatedAt":11-11-2021
      }]
   }
```


## Create a Brewery
### Method: POST
- requires authentication: true
- URL: /api/breweries/:breweryId
- Successful Response
   - Status: 200
   - Headers: application/json
   -Request Body:
```json
{
      "name":"Earth Rider",
      "description":"Wisconsin's Best",
      "addressLineOne":"111 example rd",
      "zip":"55811",
      "state":"Minnestota",
      "country":"United States"
}
```
- Response body
```json
{
      "id":2,
      "ownerId":1,
      "name":"Earth Rider",
      "description":"Wisconsin's Best",
      "addressLineOne":"111 example rd",
      "zip":"55811",
      "state":"Minnestota",
      "country":"United States",
      "rating":4,
      "lat":-77.777,
      "lng":77.777,
      "createdAt":11-11-2021,
      "updatedAt":11-11-2021,
}
```
- Error User Not logged in
   - status: 403
```json
   {
   "message":"You must be logged in to complete this action"
   }
```



## Edit Brewery Specified by ID
### Method: PUT
- requires authentication: true
- URL: /api/breweries/:breweryId
- Successful Response
   - Status: 200
   - Headers: application/json
   -Request Body:
```json
{
      "name":"Earth Rider",
      "description":"Wisconsin's Best",
      "addressLineOne":"111 example rd",
      "zip":"55811",
      "state":"Minnestota",
      "country":"United States"
}
```
- Response body
```json
{
      "id":2,
      "ownerId":1,
      "name":"Earth Rider",
      "description":"Wisconsin's Best",
      "addressLineOne":"111 example rd",
      "zip":"55811",
      "state":"Minnestota",
      "country":"United States",
      "rating":4,
      "lat":-77.777,
      "lng":77.777,
      "createdAt":11-11-2021,
      "updatedAt":11-11-2021,
}
```
- Error User Not logged in
   - status: 403
```json
   {
   "message":"You must be logged in to complete this action"
   }
```
- Error Attempted to edit non-existent brewery
   - Status: 404
```json
{
   "message":"Brewery does not exist"
}
```

## Delete Brewery Specified By ID
### Method:  DELETE
- requires authentication: true
- URL: /api/breweries/:breweryId
- Successful Response
   - Status: 200
   - Headers: application/json
   -Request Body: none
- Response Body:
```json
{
   "message":"successfully deleted"
}
```
- Error User Not logged in
   - status: 403
```json
   {
   "message":"You must be logged in to complete this action"
   }
```
- Error Attempted to delete non-existent brewery
   - Status: 404
```json
{
   "message":"Brewery does not exist"
}
```

# Brewery Likes
## Get all likes for a brewery specified by ID
### Method: GET
- requires authentication: false
- URL: /api/brewery-likes/:breweryId
- Successful Response
   - Status: 200
   - Headers: application/json
   - Request Body: none
- Response Body:
```json
[{
 "id":1,
  "ownerId":1,
  "breweryId":1,
  "createdAt":11-11-2021,
  "updatedAt":11-11-2021
},
{
 "id":1,
  "ownerId":1,
  "breweryId":1,
  "createdAt":11-11-2021,
  "updatedAt":11-11-2021
}
]
```

- Error Attempted to find non-existent brewery
   - Status: 404
```json
{
   "message":"Brewery does not exist"
}
```

## Create a like for a brewery specified by ID
### Method: POST
- requires authentication: true
- URL: /api/brewery-likes/:breweryId
- Successful Response
   - Status: 200
   - Headers: application/json
   - Request Body: none
- Response Body
```json
{
 "id":1,
  "ownerId":1,
  "breweryId":1,
  "createdAt":11-11-2021,
  "updatedAt":11-11-2021
}
```
- Error User Not logged in
   - status: 403
```json
   {
   "message":"You must be logged in to complete this action"
   }
```
- Error Attempted to post to non-existent brewery
   - Status: 404
```json
{
   "message":"Brewery does not exist"
}
```

## Delete a like for a brewery specified by ID
### Method:  DELETE
- requires authentication: true
- URL: /api/brewery-likes/:breweryId/:likeId
- Successful Response
   - Status: 200
   - Headers: application/json
   -Request Body: none
- Response Body:
```json
{
   "message":"Successfully deleted"
}
```
- Error User Not logged in
   - status: 403
```json
   {
   "message":"You must be logged in to complete this action"
   }
```
- Error Attempted to delete like for non-existent brewery
   - Status: 404
```json
{
   "message":"Brewery does not exist"
}
```

# Review Likes
## Get all likes for a review specified by ID
### Method: GET
- requires authentication: false
- URL: /api/review-likes/:reviewId
- Successful Response
   - Status: 200
   - Headers: application/json
   -Request Body:
- Response Body:
```json
[{
 "id":1,
  "ownerId":1,
  "reviewId":1,
  "createdAt":11-11-2021,
  "updatedAt":11-11-2021
},
{
 "id":2,
  "ownerId":1,
  "reviewId":1,
  "createdAt":11-11-2021,
  "updatedAt":11-11-2021
}
]
```
- Error Attempted to find likes for non-existent review
   - Status: 404
```json
{
   "message":"Brewery does not exist"
}
```

## Create a like for a review specified by ID
### Method: POST
- requires authentication: true
- URL: /api/review-likes/:reviewId
- Successful Response
   - Status: 200
   - Headers: application/json
   -Request Body:
- Response Body:
```json
{
 "id":1,
  "ownerId":1,
  "reviewId":1,
  "createdAt":11-11-2021,
  "updatedAt":11-11-2021
}
```
- Error Attempted to post likes for non-existent review
   - Status: 404
```json
{
   "message":"Brewery does not exist"
}
```

- Error User Not logged in
   - status: 403
```json
   {
   "message":"You must be logged in to complete this action"
   }
```

## Delete a like for a review specified by ID
### Method:  DELETE
- requires authentication: true
- URL: /api/review-likes/:reviewId/:likeId
- Successful Response
   - Status: 200
   - Headers: application/json
   -Request Body:
- Response Body:
```json
{
   "message":"successfully deleted"
}
```
- Error Attempted to deletelikes for non-existent review
   - Status: 404
```json
{
   "message":"Brewery does not exist"
}
```

- Error User Not logged in
   - status: 403
```json
   {
   "message":"You must be logged in to complete this action"
   }
```

# Brews
## Get all Brews from a Brewery
### Method:  DELETE
- requires authentication: false
- URL: /api/:breweryId
- Successful Response
   - Status: 200
   - Headers: application/json
   -Request Body:
- Response Body:
```json
{
   

        
          "breweryId":1,
          "name":"Sample Beer One",
          "price":6.45,
          "userId":1
        },
        {
          "breweryId":1,
          "name":"Sample Beer Two",
          "price":6.25,
          "userId":1
        },
        {
          "breweryId":1,
          "name":"Sample Beer Three",
          "price":6.75,
          "userId":1
        

      
}
```



- Error No brews exist
   - Status: 404
```json
{
   "message":"There are no beers at this location."
}
```
