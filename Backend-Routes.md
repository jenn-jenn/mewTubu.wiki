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

#### `comments`
+ `POST /api/comments` - create comment for video
+ `DELETE /api/comments` - delete comment for video

#### `likes`
+ `POST /api/likes` - like a video, AJAX call with data: {videoId}
+ `DELETE /api/likes` - unlike a video

#### `dislikes`
+ `POST /api/dislikes` - dislike a video, AJAX call with data: {videoId} 
+ `DELETE /api/dislikes` - un-dislike a video