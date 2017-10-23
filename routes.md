# Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /api/users` - sign up
+ `PATCH /api/users/:id` - edit profile

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `videos`
+ `GET /api/videos?q=SEARCH+TERM` - returns relevant videos
+ `GET /api/videos/:id` - returns video
+ `POST /api/videos` - creates a video
+ `PATCH /api/videos/:id` - edit a video
+ `DELETE /api/videos/:id` - remove a video

### `likes`
+ `POST /api/videos/:video_id/likes` - like a video
+ `DELETE /api/likes/:like_id` - unlike a video

### `comments`
+ `POST /api/videos/:id/comments` - create a comment
+ `DELETE /api/comments/:id` - delete a comment

### `replies`
+ `POST /api/comments/:id/reply` - create a reply
+ `DELETE /api/replies/:id` - delete a reply

### `subscribers`
`POST /api/users/:user_id/subscribe` - subscribe to a channel
`DELETE /api/users/:user_id/unsubscribe` - unsubscribe to a channel

---

## Frontend Routes
+ `/login`
+ `/signup`
+ `/` - video feed, homepage
+ `/channel/:userId` - channel show
+ `/upload`- upload a video
+ `/videos/:videoId` - video show
+ `/chirps/:chirpId/edit` - update a chirp
+ `/videos/:videoId/edit` - update a video
