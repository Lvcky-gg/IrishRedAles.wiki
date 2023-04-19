# REVIEWS
## Get all Reviews
### Method: GET
- requires authentication: false
- URL: /api/reviews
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
- URL /api/reviews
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
      "zip":"55811",
      "state":"Minnestota",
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
- URL: /api/brewery-likes/:breweryId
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
- URL: /api/review-likes/:breweryId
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
- URL: /api/review-likes/:breweryId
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
- URL: /api/review-likes/:breweryId
- Successful Response
   - Status: 200
   - Headers: application/json
   -Request Body:
- Response Body:
```json
{
   "message":"successfully deeted"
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