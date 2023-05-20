```javascript
{
    users: {
        1: {
            id: 1,
            firstName: "Demo",
            lastName: "User",
            email: "demo@aa.io"
        }
    },
    products: {
        1: {
            id: 1,
            productName: "Nike Hoodie",
            price: 70.00,
            brand: "Nike",
            description: "Great hoodie!",
            Reviews: [
                {
                    Id: 1,
                    ownerId: 2,
                    review: "Love it!",
                    stars: 4,
                    ReviewImages: [
                      {
                        id: 1,
                        url: "url_will_go_here"
                     }
                  ]
                }
            ],
            ProductImages: {
                id: 1,
                url: "url_will_go_here",
                preview: true
            }
        },
    },
    Cart: {
        1: {
            id: 1,
            userId: 1,
            CartItems: [
                {
                    Id: 1,
                    productId: 2,
                    quantity: 3,
                }
            ],
        },
    },
}
```