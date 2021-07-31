## Backend Routes

## users
  * GET /api/users - returns the user information of displayed cart and for the User Search feature
  * POST /api/users - sign up

## session
  * POST /api/session - log in
  * DELETE /api/session - log out

## products
  * GET /api/products - returns relevant products ( filtered by data/params )
  * GET /api/products/:id - returns a product

## reviews
  * GET /api/reviews - returns relevant reviews ( filtered by data/params )
  * GET /api/reviews/:id - returns a review
  * POST /api/reviews - creates a review
  * PATCH /api/reviews/:id - edit a review
  * DELETE /api/reviews/:id - delete a review
 
## cart
  * GET /api/cart/:id - returns a cart

## cart items
  * GET /api/cart/:id/:cartItemId - pull items in the cart

 