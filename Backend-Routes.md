# HTML
+ `GET/` `StaticPagesController#root`

# API Endpoints

###  `users`

+ `GET /api/users` - returns user account information 
+ `POST /api/users` - sign up
 
### `session`

+ `POST /api/session` -log in
+ `DELETE /api/session` -log out

### `seed_listing`

+ `GET /api/seedlistings` - returns relevant listings (filtered by `data/params`
+ `GET /api/seedlistings/:id` - returns listing

### `Reviews`
+ `GET /api/reviews` - returns reviews
+ `POST /api/reviews` - creates a listing
+ `PATCH /api/reviews/:id` - edit a listing
+ `DELETE /api/reviews/:id` - delete a listing

### `basket`
+ `GET /api/basket` - returns items in the basket
+ `DELETE /api/basket/:id` = delete item in the basket
 