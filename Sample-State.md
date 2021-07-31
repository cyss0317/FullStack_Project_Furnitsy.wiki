Sample State
```javascript
{
    entities: {
        users: {
            1: {
                id: 1,
                first name: sunny,
                email: "sunny@gmail.com"
            }
            3: {
                id: 3,
                first name: "furnitsy",
                email: "furnitsy@gmail.com"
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
                category: "couch"
            },
              1: {
                id: 2,
                name: "potato bench",
                description: "potato",
                stock: 4,
                color: "yellow",
                price: 499.00,
                category: bench
            }
        },
        cart: {
            3: {
                id: 3,
                userId: 1,
            }
        },
        cart items: {
            20: {
                id: 20,
                cartId: 3,
                products: [1, 2]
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