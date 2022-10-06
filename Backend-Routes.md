## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `Users`
* `GET /api/users/:id` - `User Profile`
* `POST /api/users` - `Create User Account`
### `Items`
* `GET /api/items` - `Full List of items`
* `GET /api/items/:id` - `Item show page`
### `Reviews`
* `POST /api/review/:id` - `Review On Product`
### `Cart`
* `GET /api/cart` - `Cart show page, show all items in cart`
* `POST /api/cart` - `Add or Remove Item to cart`
* `PATCH /api/cart/edit` - `Add or 