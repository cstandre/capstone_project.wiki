```javascript
{
    ssession: {
      id: 1,
      username: "DemoUser",
      first_name: "Demo",
      last_name: "User",
      email: "demo@aa.io",
      city: "Portland",
      zip: "97027"
    },
    products: {
        1: {
            id: 1,
            owner_id: 1,
            product_name: "Nike Sportswear Club Fleece Women\'s Oversized Crop Graphic Hoodie",
            price: 70.00,
            brand: "Nike",
            stock_quantity: 50,
            description: "Club Fleece sweatshirts, universally loved for their coziness and consistency, are for everyone. Always soft and made with a 
                          relaxed fit, they’re basics that help you do more. Cropped to meet your favorite high-waisted pants, this spacious hoodie is 
                          perfect for colder days that call for a little extra style.",
            preview_image: "img_url",
            product_images: [{
              {
                id: 1,
                image: "image_url",
                is_preview: "False"
              }
            }],
           reviews: [{
              {
                id: 1,
                owner_name: "Demo",
                header: "Must buy!"
                review: "Super comfortable and afordable."m
                stars: 5, 
                review_images: [{
                  {
                    id: 1, 
                    url: "image_url"
                  }
               }]
              }
           }]
        },
    },
    cartItems: {
      id: 1, 
      cart_id: 1, 
      product: [{
         {
           id: 1,
           owner_id: 1,
           product_name: "Nike Sportswear Club Fleece Women\'s Oversized Crop Graphic Hoodie",
           price: '70.00',
           brand: "Nike",
           stock_quantity: 3, 
           description: "Club Fleece sweatshirts, universally loved for their coziness and consistency, are for everyone. Always soft and made with a 
                         relaxed fit, they’re basics that help you do more. Cropped to meet your favorite high-waisted pants, this spacious hoodie is 
                         perfect for colder days that call for a little extra style.",
           preview_image: "image_url"
           reviews: [{
              {
                id: 1,
                owner_name: "Demo",
                header: "Must buy!"
                review: "Super comfortable and afordable."m
                stars: 5,
                review_images: [{
                  {
                    id: 1, 
                    url: "image_url"
                  }
               }]
              }
           }]
         }
      }],
      quantity: 3
    }
}
```