# User-facing routes

## `/login`

### Log in page

This page displays a log in form

* `POST /login`

## `/signup`

### Sign up page

This page displays a signup form.

* `POST /signup`

## `/`

### Home Page

This page displays an image slider and 5 products.

* `GET /`

## `/products/create`

### Add a product to seell 

This page displays a from to create a product. 

* `POST /products/create`

## `/products/:productId`

### Product Detail Page

This page displays the details of the product including images, reviews, and review images. 

* `GET /products/productId`
* `DELETE /products/productId`

## `/prodcuts/:productId/edit`

### Edit product Page 

This page displays the same form to create a product but already has the values of the product. You can make your edits and save. 

* `PUT /products/productId`

## `/products/user_store`

### View all current uses products

* `GET /products/user-cart`

## `/cart`

### Cart Detail Page 

This page will show all of the cart items in a cart. 

* `GET /cart`
* `PUT /cart`
* `DELETE /cart`