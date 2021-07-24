Sample State
```javascript
{
    entities: {
        users: {
            1: {
                id: 1,
                email: "sunny@gmail.com",
            }
            1: {
                id: 1,
                email: "sunny@gmail.com",
            }
        },
        products: {
            1: {
                id: 1,
                name: "potato couch",
                description: "potato",
                stock: 4,
                color: "blue",
                price: 499.00,
                supplierId: 3
            },
              1: {
                id: 2,
                name: "potato bench",
                description: "potato",
                stock: 4,
                color: "yellow",
                price: 499.00,
                supplierId: 3
            }
        },
        supplier: {
            3: {
                id: 3,
                name: "Ashely furniture",
            }
        },
        cart: {
            1: {
                id: 1,
                userId: 1,
                products: {
                    1: {
                        id: 2,
                        name: "potato bench",
                        price: 499.00
                    },
                    2: {
                        id: 1,
                        name: "potato couch",
                        price: 499.00
                    }
                },
                totalPrice: 998.00
            }
        },
        order: {
            10: {
                id: 10,
                userId: 1,
                orderStatus: "order is being shipped"
            }
        },
        reviews: {
            1: {
                id: 1,
                userId: 1,
                stars: 4,
                comment: "It's comfortable"
                helpful: 5
            }
        }
    },
    ui: {
        loading: true/false
    },
    errors: {
        login: ["Incorrect username/password combination"],
        reviewForm: ["comment cannot be blank"], ["minimum stars starts from 1"]
        productError: ["cannot find item you are looking for..."]
    },
    session: {currentUserId: 1 }

}