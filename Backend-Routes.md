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
+ `GET /api/listings/:id` - returns listing and its reviews

### `reviews`
+ `POST /api/reviews` - create new review on the listing
+ `DELETE /api/reviews/:reviewId` - allows user to delete the review if they are the author of the review
+ `PATCH /api/reviews/:id` - allows user to edit the review they wrote
 
### `basket_items`
+ `GET /api/users/:user_id/basket_items` - returns all the basket_item for particular user_id
+ `POST /api/users/:user_id/basket_items/new` - add new item to the basket 
+ `DELETE /api/basket_items/:basketId` - delete item from the basket
+ `PATCH /api/basket_items`/:id - user can edit items in the basket
 