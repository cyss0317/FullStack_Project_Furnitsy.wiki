Frontend routes and components

* /
  * Splash

* /login
  * SessionForm

* /signup
  * SessionForm

* /users/:userId
  * ProfileComponent(login, logout, cart, search bar, order)

* /users/:userId/:cartId
  * UserCartShow

* /users/:userId/:cartId/:order
  * UserOrderStatusShow

* /reviews/new
  * ReviewForm

* /reviews/reviewId
  * ReviewShow

* /products/new
  * ProductForm

* /products
  * ProductsIndex

* /products/:productId
  * ProductShow

* /products/:color 
  * ProductsByColorShow

* /products/:category 
  * ProductsByCategoryShow

* /products/:category/:color (bonus)
  * ProductsByCategoryByColorShow

* /products/:supplierId
  * ProductsBySupplier

* /products/:supplierId/:category (bonus)
  * ProductsBySupplierByCategory

* /products/:supplierId/:category/:color (bonus)
  * ProductsBySupplierByCategoryByColor

