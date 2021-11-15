## `users` 
|  column name |  data type | details  |
|---|---|---|
| `id`  |  integer |  not null, primary key |
| `username`  |  string |  not null, indexed, unique |
|  `email` |  string | not null, indexed, unique  |
|  `password_digest` |  string |  not null |
|  `session_token` |  string | not null, indexed, unique  |
|  `created_at` | datetime  | not null  |
|  `updated_at` |  datetime | not null  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`

## `homes` 

|  column name |  data type | details  |
|---|---|---|
| `id`  |  integer |  not null, primary key |
| `address`  |  string |  not null, indexed, unique |
|  `price` |  integer | not null, indexed  |
|  `layout` |  string |  not null |
|  `imgUrl` |  string | not null  |
|  `owner_id` |  integer | not null, indexed, foreign_key  |
|  `created_at` | datetime  | not null  |
|  `updated_at` |  datetime | not null  |

+ index on `id, unique: true`
+ index on `address, unique: true`
+ index on `price`
+ index on `owner_id, unique:true`
+ homeowner_id references `users`

## `saves` 

|  column name |  data type | details  |
|---|---|---|
| `id`  |  integer |  not null, primary key |
| `home_id`  |  integer |  not null, indexed, foreign_key |
|  `user_id` |  integer | not null, indexed, foreign_key  |
|  `created_at` | datetime  | not null  |
|  `updated_at` |  datetime | not null  |

+ `user_id` references `users`
+ `home_id` references `homes`
+ index on `[:house_id, :user_id], unique: true`




