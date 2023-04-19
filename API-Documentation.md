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
   - 

## Create a Review
### Method: POST
- requires authentication: true
-URL /api/reviews

## Edit Review Specified by ID
### Method: PUT
- requires authentication: true
- URL: /api/reviews/:reviewId

## Delete Review Specified By ID
### Method:  DELETE
- requires authentication: true
- URL: /api/reviews/:reviewId

# Breweries
## Get all Breweries
### Method: GET
- requires authentication: false

## Get a Specific Brewery
### Method: GET
- requires authentication: false

## Create a Brewery
### Method: POST
- requires authentication: true

## Edit Brewery Specified by ID
### Method: PUT
- requires authentication: true

## Delete Brewery Specified By ID
### Method:  DELETE
- requires authentication: true

# Brewery Likes
## Get all likes for a brewery specified by ID
### Method: GET
- requires authentication: false

## Create a like for a brewery specified by ID
### Method: POST
- requires authentication: true

## Delete a like for a brewery specified by ID
### Method:  DELETE
- requires authentication: true

# Review Likes
## Get all likes for a review specified by ID
### Method: GET
- requires authentication: false

## Create a like for a review specified by ID
### Method: POST
- requires authentication: true

## Delete a like for a review specified by ID
### Method:  DELETE
- requires authentication: true