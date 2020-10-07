## `users`

| Column Names  | Data Types    | Details  |
| ------------- |:-------------:| -----:|
| id    | integer | not null, primary key |
| username    | string      |   not null, unique, indexed |
| email | string      |    not null, unique, indexed  |
| password digest | string      |    not null |
| session token | string      |    not null, indexed, unique |
| timestamps | date time      |    not null |

   * index on username, unique: true
   * index on email, unique: true
   * index on session_token, unique: true

## `restaurants`

| Column Names        | Data Types         | Details  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| name      | string      |   not null |
| address | string      |    not null |
| reviewer_id | integer      |    not null, indexed, foreign key |
| timestamps    | date time      |   not null |

   * index on reviewer_id
   * `reviewer_id` references `user`

## `reviews`

| Column Names       | Data Types  | Details  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| body    | text      |   not null |
| rating | integer      |    not null |
| user_id    | integer      |   not null, indexed, foreign key |
| restaurant_id | integer      |    not null, indexed, foreign key |
| timestamps    | date time      |   not null |

   * `user_id` references `user`
   * `restaurant_id` references `restaurant`

## `reservations`
| Column Names       | Data Types  | Details  |
| ------------- |:-------------:| -----:|
| id      | integer | not null, primary key |
| number of guest      | integer      |   not null |
| date | date      |    not null |
| time | time      |    not null |
| location | string      |    not null |
| restaurant_id | integer      |    not null |
| user_id | integer      |    not null |
| timestamps | date time      |    not null |

   * `user_id` references `user`
   * `restaurant_id` references `restaurant`
