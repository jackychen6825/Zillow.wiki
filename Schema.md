## `Users` 
|  column name |  data type | details  |
|---|---|---|
| `id`  |  integer |  not null, primary key |
|  `email` |  string | not null, indexed, unique  |
|  `location` |  string |   |
|  `password_digest` |  string |  not null |
|  `session_token` |  string | not null, indexed, unique  |
|  `created_at` | datetime  | not null  |
|  `updated_at` |  datetime | not null  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ optional: `location`

## `Properties` 

|  column name |  data type | details  |
|---|---|---|
| `id`  |  integer |  not null, primary key |
| `address`  |  string |  not null, indexed, unique |
| `latitude`  |  float |  not null |
| `longitude`  |  float |  not null |
| `city`  |  string |  not null |
| `state`  |  string |  not null |
| `zipcode`  |  integer |  not null |
| `bedrooms`  |  integer |  not null |
| `bathrooms`  |  integer |  not null |
| `sqft` |  integer |  not null |
| `description`  |  text |  not null |
| `year_built`  |  integer |  not null |
| `price` |  integer | not null, indexed |
| `for_sale` |  boolean | not null (buy/rent) |
| `seller_id` |  integer | not null, indexed, foreign_key |
| `created_at` | datetime  | not null  |
| `updated_at` |  datetime | not null  |

+ index on `id, unique: true`
+ index on `address, unique: true`
+ index on `seller_id, unique:true`
+ `seller_id` references `users`

## `Saves` 

|  column name |  data type | details  |
|---|---|---|
| `id`  |  integer |  not null, primary key |
| `property_id`  |  integer |  not null, indexed, foreign_key |
|  `user_id` |  integer | not null, indexed, foreign_key  |
|  `created_at` | datetime  | not null  |
|  `updated_at` |  datetime | not null  |

+ `user_id` references `users`
+ `property_id` references `properties`
+ index on `[:property_id, :user_id], unique: true`




