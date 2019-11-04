## Backend Routes

### HTML

+ `GET / StaticPagesController#root`

### API Endpoints

#### `users`
+ `GET /api/users` - returns user information, displays username
+ `POST /api/users` - sign up new user

#### `sessions`
+ `POST /api/session` - login
+ `DELETE /api/session` - logout

#### `videos`
+ `POST /api/videos` - creates video post
+ `GET /api/videos` - returns videos
+ `GET /api/videos/:id` - returns a video
+ `PATCH /api/videos/:id` - edit a video
+ `DELETE /api/videos/:id` - removes a video

#### `likes`
+ `POST /api/videos/:video_id/likes` - like a video
+ `DELETE /api/videos/:video_id/likes` - unlike a video
