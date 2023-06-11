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

## `/products`

### Browse Page 

This page displays all products. 

* `GET /products`
* `POST /products`

## `/products/:productId`

### Product Detail Page

This page displays the details of the product including images, reviews, and review images. 

* `GET /products/productId`
* `PUT /products/productId`
* `DELETE /products/productId`

## `/cart`

### Cart Detail Page 

This page will show all of the cart items in a cart. 

* `GET /cart`
* `PUT /cart`
* `DELETE /cart`