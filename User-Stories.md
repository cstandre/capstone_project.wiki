# User Stories

## User Management

### User Registration

-   As an unregistered user, I desire a seamless sign-up process to access the website's features.
    -   When I navigate to the `/signup` page:
        -   I expect a well-designed sign-up form where I can provide my email, username, and preferred password.
        -   Upon successful completion of the sign-up form, I anticipate automatic login functionality to access the site seamlessly.
    -   If I enter invalid data on the sign-up form:
        -   I expect the website to display informative validation messages highlighting the errors I made.
        -   Additionally, I appreciate the convenience of having my valid entries (except the password) retained in the form for my ease of correction.

### User Login

-   As a registered user who is not logged in, I want a straightforward login process.
    -   When I visit the `/login` page:
        -   I expect a well-structured login form where I can enter my email and password securely.
        -   Upon successful completion of the login form, I anticipate being logged in instantly to access the website's functionality seamlessly.
    -   If I enter invalid data on the login form:
        -   I expect the website to provide clear validation messages indicating the specific errors I made.
        -   Additionally, I appreciate the convenience of having my valid entries retained in the form (except the password) for easier correction.

### Demo User Access

-   As an unregistered user, I desire a user-friendly and prominent button on both the `/signup` and `/login` pages that allows me to explore the site as a guest without signing up or logging in.
    -   When I visit either the `/signup` or `/login` pages:
        -   I should easily find a "Demo User" button that enables me to log in and access the site's features like a regular user.
    -   This feature enables me to conveniently test the website's functionality without the need to create an account or provide credentials.

### User Logout

-   As a logged-in user, I want a readily accessible logout button on the navigation bar for convenient account logout.
    -   While browsing any page on the site:
        -   I can log out of my account by clicking the logout button, which should be prominently displayed in the navigation bar.
        -   Upon logging out, I expect to be redirected to a page showing recent FauxTweets, ensuring the security of my information.

## Product Management

### Product Creation

-   As a logged-in user, I want the ability to easily create new products for selling.
    -   When I navigate to the `/products` page:
        -   I should find a straightforward process to create a new product.
    -   This feature allows me to conveniently sell my products to other users.

### Viewing Products

-   As a logged-in user, I want a dedicated area where I can conveniently view all my posted products.
    
    -   When I access the `/products/my-store` page:
        -   I expect to see a comprehensive list of all the products I have posted.
-   As a logged-in user, I want the ability to view specific product details, including associated images, reviews, and review images.
    
    -   When I visit the `/products/:productId` page:
        -   I should be able to access detailed information about the product, including reviews, review images, and product images.

### Product Updates

-   As a logged-in user, I want to easily edit my products by clicking an associated edit button.
    -   When I browse the `/products/:productId` pages:
        -   I expect to find an intuitive "Edit" button that allows me to modify the details of a product I own.
    -   This feature enables me to conveniently update the product's name, stock quantity, description, or price.

### Product Deletion

-   As a logged-in user, I want a simple way to delete my products by clicking a dedicated delete button.
    -   When I navigate to the `/products/:productId` pages:
        -   I expect to find a "Delete" button that enables me to permanently remove a product I own.

## Review Management

### Review Creation

-   As a logged-in user, I want the ability to create new reviews.
    -   When I visit the `/products/productId` page:
        -   I should find a convenient option to share my opinions about the product with other potential buyers.

### Viewing Reviews

-   As a logged-in user, I want a centralized location where I can conveniently view all the reviews I've posted.
    -   When I access the `/reviews/current` page:
        -   I expect to see a comprehensive list of all the reviews I've posted.

### Review Updates

-   As a logged-in user, I want to easily edit my reviews by clicking an associated edit button.
    -   When I browse the `/products/:productId` pages:
        -   I should find an intuitive "Edit" button that allows me to make changes to a review I own.
    -   This feature enables me to conveniently add or remove review images, as well as modify my star rating or review text.

### Review Deletion

-   As a logged-in user, I want a simple way to delete my reviews by clicking a dedicated delete button.
    -   When I navigate to the `/products/:productId` pages:
        -   I expect to find a "Delete" button that enables me to permanently remove a review I own.

## Cart Management

### Viewing My Cart

-   As a logged-in user, I want the ability to easily view the contents of my cart, including all cart items.
    -   When I access the `/cart` page:
        -   I expect to see a clear overview of all the items in my cart.

### Adding Items to My Cart

-   As a logged-in user, I want a straightforward process to add items to my cart.
    -   When I visit the `products/productId` pages:
        -   I should find a button that allows me to add the item to my cart with a single click.

### Updating My Cart

-   As a logged-in user, I want the ability to conveniently update the items in my cart.
    -   When I navigate to the `/cart` page:
        -   I expect to find options that allow me to adjust the quantity of any item in my cart.

### Removing Items from My Cart

-   As a logged-in user, I want a simple method to remove items from my cart.
    -   When I access the `/cart` page:
        -   I should find options that allow me to delete any item from my cart.