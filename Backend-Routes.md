## **HTML**
* `GET /` `StaticPagesController#root`

## **API Endpoints**
### `users`
* `POST /api/users` - sign up 

### `friends`
* `GET /api/friends/friend_id/bills` - returns the all bill history with the associated user
* `POST /api/friends` - make a new friend request
* `DESTROY /api/friends/:id` - remove a friend

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `bills`
* `GET api/bills` - returns bills
* `GET api/bills/:id` - returns bill
* `POST api/bills` - create a new bill
* `PATCH api/bills/:id` - edit a bill
* `DELETE api/bills/:id` - delete a bill

### `comments`
* `GET api/comments/:id` - returns a comment
* `POST api/comments` - create a new comment
* `DELETE api/comments/:id` - delete a comment


