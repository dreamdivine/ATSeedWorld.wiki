# HTML
+ `GET/` `StaticPagesController#root`

# API Endpoints

###  `users`

+ `GET /api/users/:id` - returns user account information 
+ `POST /api/users` - sign up
 
### `session`

+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `listings`

+ `GET /api/listings` - returns relevant listings (filtered by `data/params`)
+ `GET /api/listings/:id` - returns listing

### `reviews`
+ `GET /api/listings/:listing_id/reviews` - return review on the listing
+ `POST /api/reviews` - create new review on the listing
+ `DELETE /api/reviews/:id` - allows user to delete the review if they are the author of the review
 

### `basket_items`
+ `GET /api/users/:user_id/basket_items` - returns all the basket_item for particular user_id
+ `POST /api/users/:user_id/basket_items/new` - add new item to the basket 
+ `DELETE /api/basket_items/:id` - delete item from the basket
 