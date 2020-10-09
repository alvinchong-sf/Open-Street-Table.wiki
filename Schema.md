## `users`

| column_names  | data_types    | details  |
| ------------- |:-------------:| -----:|
| `id`    | integer | not null, primary key |
| `username`    | string      |   not null, unique, indexed |
| `email` | string      |    not null, unique, indexed  |
| `password_digest` | string      |    not null |
| `session_token` | string      |    not null, indexed, unique |
| `created_at` | datetime      |    not null |
| `updated_at` | datetime      |    not null |

   * index on `username, unique: true`
   * index on `email, unique: true`
   * index on `session_token, unique: true`

## `restaurants`

| column_names        | data_types         | details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `name`      | string      |   not null |
| `address` | string      |    not null |
| `phone_number` | integer      |    not null |
| `hours` | string      |    not null |
| `payment_option` | string      |    not null |
| `cuisine` | string      |    not null |
| `dress_code` | string      |    not null |
| `cross_street` | string      |    not null |
| `reviewer_id` | integer      |    not null, indexed, foreign key |
| `created_at` | datetime      |    not null |
| `updated_at` | datetime      |    not null |


   * index on `reviewer_id`
   * `reviewer_id` references `users`

## `reviews`

| column_names       | data_types  | details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `body`    | text      |   not null |
| `rating` | integer      |    not null |
| `user_id`    | integer      |   not null, indexed, foreign key |
| `restaurant_id` | integer      |    not null, indexed, foreign key |
| `created_at` | datetime      |    not null |
| `updated_at` | datetime      |    not null |


   * `user_id` references `users`
   * `restaurant_id` references `restaurants`
   *  indexed on `user_id`
   *  indexed on `restaurant_id`

## `reservations`
| column_names       | data_types  | details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `number_of_guest`      | integer      |   not null |
| `date` | date      |    not null |
| `time` | time      |    not null |
| `restaurant_id` | integer      |    not null, indexed, foreign key |
| `user_id` | integer      |    not null, indexed, foreign key |
| `created_at` | datetime      |    not null |
| `updated_at` | datetime      |    not null |

   * `user_id` references `users`
   * `restaurant_id` references `restaurants`
   *  indexed on `user_id`
   *  indexed on `restaurant_id`

## `cities`
| column_names       | data_types  | details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `city_name` | string      |    not null |
| `restaurant_id` | integer      |    not null, indexed, foreign key |
| `created_at` | datetime      |    not null |
| `updated_at` | datetime      |    not null |

   * `restaurant_id` references `restaurants`