# Yelp Clone end

## API Documentation

## User Profile

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```


### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/session
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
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

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "Demo",
        "lastName": "User",
        "email": "demo@aa.io",
        "username": "Demo"
      } 
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "credential": "Email or username is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/users
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "firstName": "Test",
      "lastName": "User",
      "email": "test.user@gmail.com",
      "username": "TestUser",
      "password": "password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "firstName": "Test",
      "lastName": "User",
      "email": "test.user@gmail.com",
      "username": "TestUser",
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

* Error response: User already exists with the specified username
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "username": "User with that username already exists"
      }
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
        "username": "Username is required",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
      }
    }
    ```

### Get a User's Profile 

Return current user's profile.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/users/:userId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "Demo",
        "lastName": "User",
        "email": "demo@aa.io",
        "username": "Demo",
        "reviews":[{
          "id": 1,
          "user_Id": 1,
          "restaurant_Id": 1,
          "review": "This was an awesome restaurant!",
          "stars": 5,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36"
        },
        {
          "id": 2,
          "user_Id": 1,
          "restaurant_Id": 10,
          "review": "I like this place",
          "stars": 4,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36"
        }]
      } 
    }
    ```


### Edit a User profile

Update and return an existing user's profile.

* Require Authentication: true

* Request
  * Method: PUT
  * URL: /api/user/:userId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "firstName": "Demo",
      "lastName": "User",
      "email": "demo@aa.io",
      "username": "Demo",
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "firstName": "Demo",
      "lastName": "User",
      "email": "demo@aa.io",
      "username": "Demo",
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "endDate": "username and email must be unique"
      }
    }
    ```

## Restaurants

### Get all Restaurants

Returns all the restaurants.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/restaurants
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Restaurants": [
        {
          "user_id": 1,
          "name":"Lua Viet Kitchen", 
          "price":"$$", 
          "address" : "1540 W Alabama St Ste 300", 
          "city" : "Houston",
          "state" :"TX", 
          "zipcode": 77006, 
          "country":"USA", 
          "phone_number" : "(346) 227-7047", 
          "description" : "delicious", 
          "website":"http://www.luavietkitchen.com",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "avgRating": 4.5,
          "previewImage": "image url",
        }
      ]
    }
    ```

### Get all Restaurant owned by the Current User

Returns all the restaurants owned (created) by the current user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/restaurants/current
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Restaurants": [
        {
          "user_id": 1,
          "name":"Lua Viet Kitchen", 
          "price":"$$", 
          "address" : "1540 W Alabama St Ste 300", 
          "city" : "Houston",
          "state" :"TX", 
          "zipcode": 77006, 
          "country":"USA", 
          "phone_number" : "(346) 227-7047", 
          "description" : "delicious", 
          "website":"http://www.luavietkitchen.com",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "avgRating": 4.5,
          "previewImage": "image url",
        }
      ]
    }
    ```

### Get details of a Restaurant from an id

Returns the details of a restaurant specified by its id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/restaurants/:restaurantId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          "user_id": 1,
          "name":"Lua Viet Kitchen", 
          "price":"$$", 
          "address" : "1540 W Alabama St Ste 300", 
          "city" : "Houston",
          "state" :"TX", 
          "zipcode": 77006, 
          "country":"USA", 
          "phone_number" : "(346) 227-7047", 
          "description" : "delicious", 
          "website":"http://www.luavietkitchen.com",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36" ,
          "numReviews": 5,
          "avgStarRating": 4.5,
          "restaurantImages": [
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
      "User": {
        "id": 1,
        "firstName": "Demo",
        "lastName": "User"
      }
    }
    ```

* Error response: Couldn't find a restaurant with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "restaurant couldn't be found",
      "statusCode": 404
    }
    ```

### Create a restaurant

Creates and returns a new restaurant.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/restaurants
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
       "user_id": 1,
       "name":"Testing restaurant name", 
       "price":"$$$$", 
       "address" : "1212 Testing Avenue", 
       "city" : "Houston",
       "state" :"TX", 
       "zipcode": 77006, 
       "country":"USA", 
       "phone_number" : "(123) 456-789", 
       "description" : "Traditional American food", 
       "website":"http://www.testing.com",
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
       "id":1,
       "user_id": 1,
       "name":"Testing restaurant name", 
       "price":"$$$$", 
       "address" : "1212 Testing Avenue", 
       "city" : "Houston",
       "state" :"TX", 
       "zipcode": 77006, 
       "country":"USA", 
       "phone_number" : "(123) 456-789", 
       "description" : "Traditional American food", 
       "website":"http://www.testing.com",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
       "user_id": "user id is required",
       "name":"name is required", 
       "price":"price is required", 
       "address" : "address is required", 
       "city" : "city is required",
       "state" :"state is required", 
       "zipcode": "zipcode is required", 
       "country":"country is required", 
       "phone_number" : "phone number is required", 
       "description" : "decription is required", 
       "website":"website is required"
      }
    }
    ```

### Add an Image to a restaurant based on the restaurant's id

Create and return a new image for a restaurant specified by id.

* Require Authentication: true
* Require proper authorization: restaurant must belong to the current user
* Request
  * Method: POST
  * URL: /api/restaurants/:restaurantId/images
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "url": "image url",
      "preview": true
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "url": "image url",
      "preview": true
    }
    ```

* Error response: Couldn't find a restaurant with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "restaurant couldn't be found",
      "statusCode": 404
    }
    ```

### Edit a restaurant

Updates and returns an existing restaurant.

* Require Authentication: true
* Require proper authorization: restaurant must belong to the current user
* Request
  * Method: PUT
  * URL: /api/restaurants/:restaurantId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
     "user_id": 1,
       "name":"Testing restaurant name", 
       "price":"$$$$", 
       "address" : "1212 Testing Avenue", 
       "city" : "Houston",
       "state" :"TX", 
       "zipcode": 77006, 
       "country":"USA", 
       "phone_number" : "(123) 456-789", 
       "description" : "Traditional American food", 
       "website":"http://www.testing.com",
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
       "id": 1,
       "user_id": 1,
       "name":"Testing restaurant name", 
       "price":"$$$$", 
       "address" : "1212 Testing Avenue", 
       "city" : "Houston",
       "state" :"TX", 
       "zipcode": 77006, 
       "country":"USA", 
       "phone_number" : "(123) 456-789", 
       "description" : "Traditional American food", 
       "website":"http://www.testing.com",
       "createdAt": "2021-11-19 20:39:36",
       "updatedAt": "2021-11-20 10:06:40"
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "user_id": "user id is required",
        "name":"name is required", 
        "price":"price is required", 
        "address" : "address is required", 
        "city" : "city is required",
        "state" :"state is required", 
        "zipcode": "zipcode is required", 
        "country":"country is required", 
        "phone_number" : "phone number is required", 
        "description" : "decription is required", 
        "website":"website is required",
      }
    }
    ```

* Error response: Couldn't find a restaurant with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "restaurant couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a restaurant

Deletes an existing restaurant.

* Require Authentication: true
* Require proper authorization: restaurant must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/restaurants/:restaurantId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a restaurant with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "restaurant couldn't be found",
      "statusCode": 404
    }
    ```

## REVIEWS

### Get all Reviews of the Current User

Returns all the reviews written by the current user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/reviews/current
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "reviews": [
        {
          "id": 1,
          "user_Id": 1,
          "restaurant_Id": 1,
          "review": "This was an awesome restaurant!",
          "stars": 5,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36" ,
          "user": {
            "id": 1,
            "email_address": "demo@aa.io",
            "firstname": "Demo",
            "lastname": "User",
            "username": "Demo"
          },
          "restaurant": {
            "id": 1,
            "user_id": 1,
            "name":"Lua Viet Kitchen", 
            "price":"$$", 
            "address" : "1540 W Alabama St Ste 300", 
            "city" : "Houston",
            "state" :"TX", 
            "zipcode": 77006, 
            "country":"USA", 
            "phone_number" : "(346) 227-7047", 
            "description" : "delicious", 
            "website":"http://www.luavietkitchen.com"
          },
          "reviewImages": [
            {
              "id": 11,
              "review_id": 1,
              "url": "image url",
              "updateAt": "Tue, 14 Feb 2023 00:17:32 GMT",
              "createAt": "Tue, 14 Feb 2023 00:17:32 GMT"
            }
          ]
        }
      ]
    }
    ```

### Get all Reviews by a restaurant's id

Returns all the reviews that belong to a restaurant specified by id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/restaurants/:restaurantId/reviews
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "reviews": [
        {
          "id": 1,
          "user_Id": 1,
          "restaurant_Id": 1,
          "review": "This was an awesome restaurant!",
          "stars": 5,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36" ,
          "user": {
            "id": 1,
            "email_address": "demo@aa.io",
            "firstname": "Demo",
            "lastname": "User",
            "username": "Demo"
          },
          "restaurant": {
            "address": "1540 W Alabama St Ste 300",
            "city": "Houston",
            "country": "USA",
            "description": "delicious",
            "id": 1,
            "name": "Lua Viet Kitchen",
            "phone_number": "(346) 227-7047",
            "price": "$$",
            "state": "TX",
            "user_id": 1,
            "website": "http://www.luavietkitchen.com",
            "zipcode": 77006
            },
          "reviewImages": [
            {
              "id": 11,
              "review_id": 1,
              "url": "image url",
              "updateAt": "Tue, 14 Feb 2023 00:17:32 GMT",
              "createAt": "Tue, 14 Feb 2023 00:17:32 GMT"
            }
          ],
        }
      ]
    }
    ```

* Error response: Couldn't find a restaurant with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "restaurant couldn't be found",
      "statusCode": 404
    }
    ```

### Create a Review for a restaurant based on the restaurant's id

Create and return a new review for a restaurant specified by id.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/restaurants/:restaurantId/reviews
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "review": "This was an awesome restaurant!",
      "stars": 5,
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "restaurant_id": 1,
      "review": "This was an awesome restaurant!",
      "rating": 5,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "review": "Review text is required",
        "rating": "Rating must be an integer from 1 to 5",
      }
    }
    ```

* Error response: Couldn't find a restaurant with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "restaurant couldn't be found",
      "statusCode": 404
    }
    ```

* Error response: Review from the current user already exists for the restaurant
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already has a review for this restaurant",
      "statusCode": 403
    }
    ```

### Add an Image to a Review based on the Review's id

Create and return a new image for a review specified by id.

* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
  * Method: POST
  * URL: /api/reviews/:reviewId/images
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "url": "image url"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "review_id": 1,
      "url": "image url",
      "createdAt": "Thu, 16 Feb 2023 06:55:28 GMT",
      "updatedAt": "Thu, 16 Feb 2023 06:55:28 GMT",
    }
    ```

* Error response: Couldn't find a Review with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Review couldn't be found",
      "statusCode": 404
    }
    ```

* Error response: Cannot add any more images because there is a maximum of 10
  images per resource
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Maximum number of images for this resource was reached",
      "statusCode": 403
    }
    ```

### Edit a Review

Update and return an existing review.

* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
  * Method: PUT
  * URL: /api/reviews/:reviewId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "review": "This was an awesome restaurant!",
      "stars": 5,
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "user_Id": 1,
      "restaurant_Id": 1,
      "review": "This was an awesome restaurant!",
      "rating": 5,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-20 10:06:40"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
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
  * Body:

    ```json
    {
      "message": "Review couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a Review

Delete an existing review.

* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/reviews/:reviewId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a Review with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Review couldn't be found",
      "statusCode": 404
    }
    ```


## IMAGES

### Delete a restaurant Image

Delete an existing image for a restaurant.

* Require Authentication: true
* Require proper authorization: restaurant must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/restaurant-images/:imageId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a restaurant Image with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "restaurant Image couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a Review Image

Delete an existing image for a Review.

* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/review-images/:imageId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find a Review Image with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Review Image couldn't be found",
      "statusCode": 404
    }
    ```

## Add Query Filters to Get All restaurants

Return restaurants filtered by query parameters.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/restaurants
  * Query Parameters
    * page: integer, minimum: 1, maximum: 10, default: 1
    * size: integer, minimum: 1, maximum: 20, default: 20
    * minPrice: decimal, optional, minimum: 0
    * maxPrice: decimal, optional, minimum: 0
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "restaurants":[
        {
          "id": 1,
          "user_id": 1,
          "name":"Testing restaurant name", 
          "price":"$$$$", 
          "address" : "1212 Testing Avenue", 
          "city" : "Houston",
          "state" :"TX", 
          "zipcode": 77006, 
          "country":"USA", 
          "phone_number" : "(123) 456-789", 
          "description" : "Traditional American food", 
          "website":"http://www.testing.com",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "avgRating": 4.5,
          "previewImage": "image url"
        }
      ],
      "page": 2,
      "size": 25
    }
    ```

* Error Response: Query parameter validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "page": "Page must be greater than or equal to 1",
        "size": "Size must be greater than or equal to 1",
        "minPrice": "Maximum price must be greater than or equal to 0",
        "maxPrice": "Minimum price must be greater than or equal to 0"
      }
    }
    ```