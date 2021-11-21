# HTML
+ `GET /` - `StaticPagesController#root`
# API Endpoints
## `users`
+ `POST /api/users` - sign up
## `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out
## `properties`
+ `GET /api/properties` - returns relevant properties 
+ `GET /api/properties/:id` - returns a property
+ `POST /api/properties` - creates a property 
+ `PATCH /api/properties/:id` - edit a property
+ `DELETE /api/properties/:id` - remove a property
## `saves`
+ `POST /api/saves` - save a property
+ `DELETE /api/saves/:id` - unsave a property