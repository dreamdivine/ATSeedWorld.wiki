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

+ `GET /api/seedlistings` - returns relevant listings (filtered by `data/params`
+ `GET /api/seedlistings/:id` - returns listing


### `basket`
+ `GET /api/basket` - returns items in the basket
+ `DELETE /api/basket/` = delete item in the basket
 