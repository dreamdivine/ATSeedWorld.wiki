# `user`

| **column name**   | **data type** | **details**                 |   |   |
|-------------------|---------------|-----------------------------|---|---|
| `id`              | integer       | null false, indexed, unique |   |   |
| `username`        | string        | null false, indexed, unique |   |   |
| `email`           | string        | null false, indexed, unique |   |   |
| `password_digest` | string        | null false                  |   |   |
| `session_token`   | string        | null false, indexed, unique |   |   |
| `first_name`      | string        | null false                  |   |   |
| `last_name`       | string        | null false                  |   |   |
| `date_of_birth`   | date          | null false                  |   |   |
| `created_at`      | datetime      | null false                  |   |   |
| `update_at`       | datetime      | null false                  |   |   |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ has_many `wishList, seed listing and reviews`

# `seed listing`

| **column name** | **data type** | **details**                            |   |   |
|-----------------|---------------|----------------------------------------|---|---|
| `id`            | integer       | not null, indexed, unique, primary key |   |   |
| `title`         | string        | not null                               |   |   |
| `category`      | string        | not null                               |   |   |
| `type `         | string        | not null                               |   |   |
| `price`         | float         | not null                               |   |   |
| `description`   | text          | not null                               |   |   |
| `seed count`    | integer       | not null                               |   |   |
| `buyer_id`      | integer       | not null, indexed, unique, foreign key |   |   |
| `updated_at`    | datetime      | not null                               |   |   |
| `created_at`    | datetime      | not null                               |   |   |

+ index on `buyer_id`
+ `buyer_id` references `user`
+ has_many reviews

# `bucket/basket`

| **column name**   | **data type** | **details**                            |   |   |
|-------------------|---------------|----------------------------------------|---|---|
| `id`              | integer       | not null, indexed, unique, primary key |   |   |
| `quantity`        | datetime      | not null                               |   |   |
| `buyer_id.      ` | integer       | not null, indexed, foreign key         |   |   |
| `listing_id`      | integer       | not null, indexed, foreign key         |   |   |
| `updated_at`      | datetime      | not null                               |   |   |
| `created_at`      | datetime      | not null                               |   |   |

+ `buyer_id` references `users`
+ index on `buyer_id` 
+ index on `listing_id`
+ `listing_id` references `listing`

# `review`

| **column name** | **data type** | **details**                            |   |   |
|-----------------|---------------|----------------------------------------|---|---|
| `id`            | integer       | not null, indexed, unique, primary key |   |   |
| `user_id`       | integer       | not null, indexed, foreign key         |   |   |
| `rating`        | integer       | not null                               |   |   |
| `body`          | text          | not null                               |   |   |
| `reviewer_name` | text          | not null                               |   |   |
| `listing_id`    | integer       | not null, indexed, foreign key         |   |   |
| `updated_at`    | datetime      | not null                               |   |   |
| `created_at`    | datetime      | not null                               |   |   |

+ `user_id` references `user`
+ `listing_id` references `listing`
+ index on `user_id`
+ index on `listing_id`


