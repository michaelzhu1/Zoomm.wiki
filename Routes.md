# Routes

## API Endpoints
# **`users`**
* `GET /api/users/:id` - get one single user information 
* `POST /api/users` - sign up
* `PATCH /api/users/:id/edit` - edit user information
# **`photos`**
* `GET /api/photos` - returns relevant photos (filtered by `data/params`)
* `GET /api/photos/:id` - returns photo
* `POST /api/photos` - creates a photo
* `PATCH /api/photos/:id` - edit a photo
* `DELETE /api/photos/:id` - remove a photo
# **`session`**
* `POST /api/session` - log in
* `DELETE /api/session/:id` - log out 
# **`follows`**
* `POST /api/users/:id/follow` - follow a specific user
* `DELETE /api/users/:id/unfollow` - unfollow a specific user 

***
## Frontend Routes


