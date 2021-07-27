## Backend Routes

## users
  * GET /api/users - returns the user information of displayed chirps and for the User Search feature
  * POST /api/users - sign up

## session
  * POST /api/session - log in
  * DELETE /api/session - log out

## products
  * GET /api/products - returns relevant products ( filtered by data/params )
  * GET /api/products/:id - returns a product
  * POST /api/products - creates a product
  * PATCH /api/products/:id - edit a product
  * DELETE /api/products/:id - delete a product 

## supplier
  * GET /api/suppliers - returns all supplier 
  * GET /api/suppliers/:id - returns a supplier
  * POST /api/suppliers - creates a supplier
  * PATCH /api/suppliers/:id - edit a supplier
  * DELETE /api/supplier/:id - delete a supplier 

## reviews
  * GET /api/reviews - returns relevant reviews ( filtered by data/params )
  * GET /api/reviews/:id - returns a review
  * POST /api/reviews - creates a review
  * PATCH /api/reviews/:id - edit a review
  * DELETE /api/reviews/:id - delete a review
 
## cart
  * GET /api/cart - returns relevant cart ( filtered by data/params )
  * GET /api/cart/:id - returns a cart
  * PATCH /api/products/:id - edit a cart
 
## order
  * GET /api/order - returns relevant orders ( filtered by data/params )
  * GET /api/order/:id - returns a order
  * POST /api/order - creates a order
  * PATCH /api/order/:id - edit a order
  * DELETE /api/order/:id - delete a order 