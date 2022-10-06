## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints(BackEnd)

### `users`
* `GET /api/users/:id` - user Profile
* `POST /api/users` - create user

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `Products`
* `GET /api/products` - list of product
* `GET /api/products/:id` - product show page
### `Reviews`
* `POST /api/review/` - create review
* `PATCH /api/review/:id` - edit review
* `DELETE /api/review/:id` - remove review
### `Cart`
* `GET /api/cart` - `Cart show page, show all items in cart`
* `POST /api/cart` - `Add or Remove Item to cart`
