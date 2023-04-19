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
   -Body:none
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
-URL /api/reviews
- Successful Response
   - Status: 200
   - Headers: application/json
   -Body:

## Edit Review Specified by ID
### Method: PUT
- requires authentication: true
- URL: /api/reviews/:reviewId
- Successful Response
   - Status: 200
   - Headers: application/json
   -Body:

## Delete Review Specified By ID
### Method:  DELETE
- requires authentication: true
- URL: /api/reviews/:reviewId
- Successful Response
   - Status: 200
   - Headers: application/json
   -Body:

# Breweries
## Get all Breweries
### Method: GET
- requires authentication: false
- URL: /api/breweries
- Successful Response
   - Status: 200
   - Headers: application/json
   -Body:

## Get a Specific Brewery
### Method: GET
- requires authentication: false
- URL: /api/breweries/:breweryId
- Successful Response
   - Status: 200
   - Headers: application/json
   -Body:

## Create a Brewery
### Method: POST
- requires authentication: true
- URL: /api/breweries/:breweryId
- Successful Response
   - Status: 200
   - Headers: application/json
   -Body:

## Edit Brewery Specified by ID
### Method: PUT
- requires authentication: true
- URL: /api/breweries/:breweryId
- Successful Response
   - Status: 200
   - Headers: application/json
   -Body:

## Delete Brewery Specified By ID
### Method:  DELETE
- requires authentication: true
- URL: /api/breweries/:breweryId
- Successful Response
   - Status: 200
   - Headers: application/json
   -Body:

# Brewery Likes
## Get all likes for a brewery specified by ID
### Method: GET
- requires authentication: false
- URL: /api/brewery-likes/:breweryId
- Successful Response
   - Status: 200
   - Headers: application/json
   -Body:

## Create a like for a brewery specified by ID
### Method: POST
- requires authentication: true
- URL: /api/brewery-likes/:breweryId
- Successful Response
   - Status: 200
   - Headers: application/json
   -Body:

## Delete a like for a brewery specified by ID
### Method:  DELETE
- requires authentication: true
- URL: /api/brewery-likes/:breweryId
- Successful Response
   - Status: 200
   - Headers: application/json
   -Body:

# Review Likes
## Get all likes for a review specified by ID
### Method: GET
- requires authentication: false
- URL: /api/review-likes/:breweryId
- Successful Response
   - Status: 200
   - Headers: application/json
   -Body:

## Create a like for a review specified by ID
### Method: POST
- requires authentication: true
- URL: /api/review-likes/:breweryId
- Successful Response
   - Status: 200
   - Headers: application/json
   -Body:

## Delete a like for a review specified by ID
### Method:  DELETE
- requires authentication: true
- URL: /api/review-likes/:breweryId
- Successful Response
   - Status: 200
   - Headers: application/json
   -Body: