## USER AUTHENTICATION/AUTHORIZATION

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

### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/session
  * Body: none

* Successful Response when there is a logged in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "username": "johnsmith01",
        "email": "john.smith@gmail.com",
        "city": "Gladstone",
        "zip": "97027"
      }
    }
    ```

* Successful Response when there is no logged in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": null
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
      "credential": "john.smith@gmail.com",
      "password": "secret password"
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
        "username": "johnsmith01",
        "email": "john.smith@gmail.com",
        "city": "Gladstone",
        "zip": "97027"
        "token": ""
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
      "errors": [
        "Email is required",
        "Password is required"
      ]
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
      "first_name": "John",
      "last_name": "Smith",
      "username": "JohnSmith01",
      "email": "john.smith@gmail.com",
      "street_address": "123 Test Ave",
      "city": "Gladstone",
      "state": "OR",
      "zip": "97027",
      "password": "secret password"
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
        "username": "johnsmith01"
        "email": "john.smith@gmail.com",
        "city": "Gladstone",
        "zip": "97027"
        "token": ""
      }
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
      "errors": [
        "User with that email already exists",
        "User with that username already exists"
      ]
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
      "errors": [
        "Invalid email",
        "First Name is required",
        "Last Name is required",
        "Username is required",
        "Street Address is required",
        "City is required",
        "State is required",
        "Zip is required"
      ]
    }
    ```

## Products

### Get all products

Returns all the products.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/products
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Products": [
        {
          "id": 1,
          "owner_id": 1,
          "product_name": "Nike Hoodie",
          "price": 70.00,
          "brand": "Nike",
          "stock_quantity": 50,
          "description": "Winter Weather Durable",
          "preview_image": [
             {
               "id": 1,
               "image": "imageurl"
               "is_preview": true,
             }
          ],
          "reviews": [
             {
               "id": 1,
               "owner_name": John,
               "header": "Super warm!",
               "review": "I bought this about a year ago, wear it all the time and it's still holding it's value! If you're unsure about purchasing this 
                          product, just do it!",
               "stars": 5
             }
          ],
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        }
      ]
    }
    ```

### Get all products owned by the Current User

Returns all the products owned (created) by the current user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/products/current
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Products": [
        {
          "id": 1,
          "owner_id": 1,
          "product_name": "Nike Hoodie",
          "price": 70.00,
          "brand": "Nike",
          "stock_quantity": 50,
          "description": "Winter Weather Durable",
          "Reviews": [
             {
               "id": 1,
               "owner_name": John,
               "header": "Super warm!",
               "review": "I bought this about a year ago, wear it all the time and it's still holding it's value! If you're unsure about purchasing this 
                          product, just do it!",
               "stars": 5
             }
          ],
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        }
      ]
    }
    ```

### Get details of a product from an id

Returns the details of a product specified by its id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/products/:productId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "owner_id": 1,
      "product_name": "Nike Hoodie",
      "price": 70.00,
      "brand": "Nike",
      "stock_quantity": 50,
      "description": "Winter Weather Durable",
      "product_images": [
         {
           "id": 1,
           "image": "image_url",
           "is_preview": true,
         },
         {
           "id": 1,
           "image": "image_url",
           "is_preview": false,
         }
      ],
      "reviews": [
        {
          "id": 1,
          "owner_name": John,
          "header": "Super warm!",
          "review": "I bought this about a year ago, wear it all the time and it's still holding it's value! If you're unsure about purchasing this 
                     product, just do it!",
          "stars": 5
        }
      ],
    }
    ```

* Error response: Couldn't find a product with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Product couldn't be found",
      "statusCode": 404
    }
    ```

### Create a product

Creates and returns a new product.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/products
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "product_name": "Running Shoes",
      "price": 120.00,
      "brand": "Nike",
      "stock_quantity": 200,
      "description": "Will make you a better runner"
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
      "owner_id": 1,
      "product_name": "Nike Hoodie",
      "price": 70.00,
      "brand": "Nike",
      "stock_quantity": 200,
      "description": "Winter Weather Durable",
      "product_images": [],
      "reviews": [],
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
      "errors": [
        "Product Name is required",
        "Price is required",
        "Brand is required",
        "Stock Quantity is required",
        "Description is required"
      ]
    }
    ```

### Add an image to a product based on the product's id

Create and return a new image for a product specified by id.

* Require Authentication: true
* Require proper authorization: Product must belong to the current user
* Request
  * Method: POST
  * URL: /api/images/:productId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "image": "image url",
      "is_preview": true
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
      "images": "image url",
      "is_preview": true
    }
    ```

* Error response: Couldn't find a product with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Product couldn't be found",
      "statusCode": 404
    }
    ```

### Edit a product

Updates and returns an existing product.

* Require Authentication: true
* Require proper authorization: Product must belong to the current user
* Request
  * Method: PUT
  * URL: /api/products/:productId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "owner_id": 1,
      "product_name": "Running Shoes",
      "price": 120.00,
      "brand": "Nike",
      "stock_quantity": 100,
      "description": "Will make you a better runner"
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
      "owner_id": 1,
      "product_name": "Nike Hoodie",
      "price": 70.00,
      "brand": "Nike",
      "stock_quantity": 100,
      "description": "Winter Weather Durable",
      "product_images": [],
      "reviews": [],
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
      "errors": [
        "Product Name is required",
        "Price is required",
        "Brand is required",
        "Stock Quantity is required",
        "Description is required"
      ]
    }
    ```

* Error response: Couldn't find a product with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Product couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a product

Deletes an existing product.

* Require Authentication: true
* Require proper authorization: Product must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/products/:productId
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

* Error response: Couldn't find a product with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Product couldn't be found",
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
      "Reviews": [
        {
          "id": 1,
          "userId": 1,
          "productId": 1,
          "review": "I wear my new hoodie all the time, so comfortable!",
          "stars": 5,
          "User": {
            "id": 1,
            "firstName": "John",
            "lastName": "Smith"
          },
          "Product": {
            "productName": "Nike Hoodie",
            "price": 70.00,
            "brand": "Nike",
            "stockQuantity": 50,
            "description": "Winter Weather Durable",
            "previewImage": "image url"
          },
          "ReviewImages": [
            {
              "id": 1,
              "url": "image url"
            }
          ]
        }
      ]
    }
    ```

### Get all Reviews by a product's id

Returns all the reviews that belong to a product specified by id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/products/:productId/reviews
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Reviews": [
        {
          "id": 1,
          "userId": 1,
          "productId": 1,
          "review": "I wear my new hoodie all the time, so comfortable!",
          "stars": 5,
          "User": {
            "id": 1,
            "firstName": "John",
            "lastName": "Smith"
          },
          "ReviewImages": [
            {
              "id": 1,
              "url": "image url"
            }
          ],
        }
      ]
    }
    ```

* Error response: Couldn't find a product with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Product couldn't be found",
      "statusCode": 404
    }
    ```

### Create a review for a product based on the product's id

Create and return a new review for a product specified by id.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/products/:productId/reviews
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "review": "Shoes fit great!",
      "stars": 5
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
      "productId": 2,
      "review": "Shoes fit great!",
      "stars": 5,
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
      "errors": [
        "Review text is required",
        "Stars must be an integer from 1 to 5",
      ]
    }
    ```

* Error response: Couldn't find a product with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Product couldn't be found",
      "statusCode": 404
    }
    ```

* Error response: Review from the current user already exists for the product
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already has a review for this product",
      "statusCode": 403
    }
    ```

### Add an image to a review based on the review's id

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
      "url": "image url"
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
      "review": "Shoes fit perfect!",
      "stars": 5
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
      "userId": 1,
      "poductId": 2,
      "review": "Shoes fit perfect!",
      "stars": 5,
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
      "errors": [
        "Review text is required",
        "Stars must be an integer from 1 to 5",
      ]
    }
    ```

* Error response: Couldn't find a review with the specified id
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

### Delete a review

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

## CART

### Get all of the Current User's cart items

Return all the cart items that the current user has selected.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/cart
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "CartItems": [
        {
          "id": 1,
          "Products": [
              {
                "id": 1,
                "owner_id": 1,
                "product_name": "Nike Hoodie",
                "price": 70.00,
                "brand": "Nike",
                "stock_quantity": 50,
                "description": "Good for outdoors"
                "preview_image" {[
                  "id": 1,
                  "image": "image_url",
                  "is_preview": True
               ]},
               "product_images": {[
                {
                  "id": 2,
                  "image": "image_url",
                  "is_preview": False
                },
                {
                  "id": 3,
                  "image": "image_url",
                  "is_preview": False
                }
              ]},
              "reviews": {[
                {
                  "id": 1,
                  "owner_name": "Jane",
                  "header": "Perfect Fit",
                  "review": "This product is true to size."
                  "stars": 4,
                  "review_images": {[
                   {
                     "id": 1,
                     "image": "image_url"
                     "review_id" 1
                   }
                 ]}
                }
              ]},
             }
            ],
          "qauntity": 3,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36"
        }
      ]
    }
    ```

### Add cart items to your cart

Add product to cart and return cart.

* Require Authentication: true
* Require proper authorization: Product must NOT belong to the current user
* Request
  * Method: POST
  * URL: /api/products/:productId/cart
  * Body:

    ```json
    {
      "quantity": 3
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "CartItems": [
        {
          "id": 1,
          "Products": [
              {
                "id": 1,
                "owner_id": 1,
                "product_name": "Nike Hoodie",
                "price": 70.00,
                "brand": "Nike",
                "stock_quantity": 50,
                "description": "Good for outdoors"
                "preview_image" {[
                  "id": 1,
                  "image": "image_url",
                  "is_preview": True
               ]},
               "product_images": {[
                {
                  "id": 2,
                  "image": "image_url",
                  "is_preview": False
                },
                {
                  "id": 3,
                  "image": "image_url",
                  "is_preview": False
                }
              ]},
              "reviews": {[
                {
                  "id": 1,
                  "owner_name": "Jane",
                  "header": "Perfect Fit",
                  "review": "This product is true to size."
                  "stars": 4,
                  "review_images": {[
                   {
                     "id": 1,
                     "image": "image_url"
                     "review_id" 1
                   }
                 ]}
                }
              ]},
             }
            ],
          "qauntity": 3,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36"
        }
      ]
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
      "errors": [
        "Quantity cannot be less than 0"
      ]
    }
    ```

* Error response: Couldn't find a product with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Product couldn't be found",
      "statusCode": 404
    }
    ```

* Error response: Quantity conflict
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Sorry, this product is low in stock and your requested quantity amount is too high",
      "statusCode": 403,
      "errors": [
        "Product is low in stock"
      ]
    }
    ```

### Edit a cart item

Update and return an existing cart item.

* Require Authentication: true
* Require proper authorization: cart item must belong to the current user
* Request
  * Method: PUT
  * URL: /api/cart/:itemId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "quantity": 2
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "CartItems": [
        {
          "id": 1,
          "Products": [
              {
                "id": 1,
                "owner_id": 1,
                "product_name": "Nike Hoodie",
                "price": 70.00,
                "brand": "Nike",
                "stock_quantity": 50,
                "description": "Good for outdoors"
                "preview_image" {[
                  "id": 1,
                  "image": "image_url",
                  "is_preview": True
               ]},
               "product_images": {[
                {
                  "id": 2,
                  "image": "image_url",
                  "is_preview": False
                },
                {
                  "id": 3,
                  "image": "image_url",
                  "is_preview": False
                }
              ]},
              "reviews": {[
                {
                  "id": 1,
                  "owner_name": "Jane",
                  "header": "Perfect Fit",
                  "review": "This product is true to size."
                  "stars": 4,
                  "review_images": {[
                   {
                     "id": 1,
                     "image": "image_url"
                     "review_id" 1
                   }
                 ]}
                }
              ]},
             }
            ],
          "qauntity": 2,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36"
        }
      ]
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
      "errors": [
        "Quantity cannot be lower than 0"
      ]
    }
    ```

* Error response: Couldn't find a cart item with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Product couldn't be found",
      "statusCode": 404
    }
    ```

* Error response: Quantity conflict
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Sorry, this product is low in stock and your quantity request is too high.",
      "statusCode": 403,
      "errors": [
        "Product is low in stock",
      ]
    }
    ```

### Delete a cart item

Delete an existing cart item.

* Require Authentication: true
* Require proper authorization: cart item must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/cart/:itemId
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

* Error response: Couldn't find an item with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Product couldn't be found",
      "statusCode": 404
    }
    ```

## IMAGES

### Delete a product image

Delete an existing image for a product.

* Require Authentication: true
* Require proper authorization: Product must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/productImages/:imageId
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

* Error response: Couldn't find a product image with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Product Image couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a Review Image

Delete an existing image for a review.

* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/reviewImages/:imageId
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

* Error response: Couldn't find a review image with the specified id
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