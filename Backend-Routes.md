## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints(BackEnd)

### `users`
* `GET /api/users/:id` - user profile
* `POST /api/users` - create user

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `products`
* `GET /api/products` - list of products
* `GET /api/products/:id` - product show page
### `reviews`
* `POST /api/reviews/` - create review
* `PATCH /api/reviews/:id` - edit review
* `DELETE /api/reviews/:id` - remove review
### `carts`
* `GET /api/carts` - cart show page
* `POST /api/carts` - add or remove cart
* `PATCH /api/carts/:id` - edit cart
* `DELETE /api/carts/:id` - remove cart
