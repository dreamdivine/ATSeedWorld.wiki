# `users`

| **column name**   | **data type** | **details**                 |   
|-------------------|---------------|-----------------------------|
| `id`              | integer       | null false, indexed, unique |   
| `username`        | string        | null false, indexed, unique |   
| `email`           | string        | null false, indexed, unique |   
| `password_digest` | string        | null false                  |   
| `session_token`   | string        | null false, indexed, unique |   
| `first_name`      | string        | null false                  |   
| `last_name`       | string        | null false                  |     
| `created_at`      | datetime      | null false                  |   
| `update_at`       | datetime      | null false                  |   

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ has_many `wishList`, `listing` and `reviews`

# `listings`

| **column name** | **data type** | **details**                            |   
|-----------------|---------------|----------------------------------------|
| `id`            | integer       | not null, indexed, unique, primary key |   
| `title`         | string        | not null, indexed                      |   
| `category`      | string        | not null, indexed                      |   
| `type `         | string        | not null, indexed                      |   
| `price`         | float         | not null                               |   
| `description`   | text          | not null                               |   
| `seed_count`    | integer       | not null                               |   
| `updated_at`    | datetime      | not null                               |   
| `created_at`    | datetime      | not null                               |   

+ index on `user_id`
+ has_many `reviews`

# `basket_items`

| **column name**   | **data type** | **details**                            |   
|-------------------|---------------|----------------------------------------|
| `id`              | integer       | not null, indexed, unique, primary key |   
| `quantity`        | datetime      | not null                               |   
| `user_id`        | integer       | not null, indexed, foreign key         |   
| `listing_id`      | integer       | not null, indexed, foreign key         |   
| `updated_at`      | datetime      | not null                               |   
| `created_at`      | datetime      | not null                               |   

+ `user_id` references `users`
+ index on `user_id` 
+ index on `listing_id`
+ has_many `listings`
+ `listing_id` references `listing`

# `reviews`

| **column name** | **data type** | **details**                            |   
|-----------------|---------------|----------------------------------------|
| `id`            | integer       | not null, indexed, unique, primary key |   
| `user_id`       | integer       | not null, indexed, foreign key         |   
| `rating`        | integer       | not null                               |   
| `body`          | text          | not null                               |   
| `listing_id`    | integer       | not null, indexed, foreign key         |   
| `updated_at`    | datetime      | not null                               |   
| `created_at`    | datetime      | not null                               |   

+ `user_id` references `user`
+ `listing_id` references `listing`
+ index on `user_id`
+ index on `listing_id`


