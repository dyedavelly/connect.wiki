## HTML

+ `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
+ `POST /api/users` - Sign up


### `session`
+ `GET /api/session` - restore session
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `POSTS`
+ `GET /api/posts/:id` - returns all posts of a specific user
+ `POST /api/posts` - creates a post
+ `PATCH /api/posts/:id` - edit a post
+ `DELETE /api/posts/:id` - delete a post

### `comments`
+ `GET /api/comments/:id` - returns all comments of a specific post
+ `POST /api/comments/:id` - create a comment
+ `PATCH /api/comments/:id` - edit a comment
+ `DELETE /api/comments/:id` - delete a comment

### `connections`
+ `GET /api/connections/:id` - returns all connections of a user


