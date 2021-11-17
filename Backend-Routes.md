# HTML
+ `GET/` `StaticPagesController#root`

# API Endpoints

###  `users`

+ `GET /api/users` - returns user account information 
+ `POST /api/users` - sign up
 
### `session`

+ `POST /api/session` -log in
+ `DELETE /api/session` -log out

### `listings`

+ `GET /api/listings` - returns relevant listings (filtered by `data/params`
+ `GET /api/listings/:id` - returns listing

### `reviews`
+ `GET /api/reviews` - return review on the listing
+ `POST /api/reviews` - create new review on the listing
+ `DELETE /api/reviews/:id` - allows user to delete the review if they are the author of the review. 

### `basket`
+ `GET /api/basket` - returns items in the basket
+ `DELETE /api/basket/listingId` = delete listing from the basket
 