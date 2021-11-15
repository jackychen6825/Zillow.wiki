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
|  `composition` |  string |  not null |
|  `image_url` |  string | not null  |
|  `created_at` | datetime  | not null  |
|  `updated_at` |  datetime | not null  |

+ index on `id, unique: true`
+ index on `address, unique: true`
+ index on `price, unique: true`


