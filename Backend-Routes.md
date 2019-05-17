# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `users`
+ `GET /api/users/:id` - returns user information of displayed posts
+ `POST /api/users` - sign up

### `servers`
+ `GET /api/servers` - returns servers filtered by `private` and `data`/`params`
+ `GET /api/servers/:id` - returns server
+ `POST /api/servers` - creates a new server
+ `DELETE /api/servers/:id` - deletes server
+ `PATCH /api/servers/:id` - updates server

### `channels`
+ `GET /api/servers/:server_id/channels` - returns channels in server filtered by `private` and `data`/`params`
+ `GET /api/channels/:id` - returns channel
+ `POST /api/servers/:server_id/channels` - creates a new channel in the server
+ `DELETE /api/channels/:id` - deletes channel
+ `PATCH /api/channels/:id` - updates channel

### `posts`
+ `GET /api/channels/:channel_id/posts` - returns all posts in channel
+ `GET /api/posts/:id` - returns post
+ `POST /api/channels/:channel_id/posts` - creates a new post in the channel
+ `DELETE /api/posts/:id` - deletes post
+ `PATCH /api/posts/:id` - updates post

### `reactions`
+ `POST /api/posts/:post_id/reactions` - reacts to a post
+ `DELETE /api/reactions/:id` - deletes a reaction

#### Notes:
// Servers will be filtered multiple ways. A private server will not be returned unless the user has access to (joined) the server. Similarly, only servers that have been joined will be returned when rendering a user's personal index.
// Channels will be filtered and returned similarly to servers.