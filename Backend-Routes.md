## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - sign up a new user, displays current user info

### `session`
* `POST /api/session` - log in - returns current user info
* `DELETE /api/session` - log out

### `artworks`
* `GET /api/artworks/:id` - shows a particular artwork
* `GET /api/artworks` - shows all artworks
* `GET /api/artworks/search` - custom route, used with query string - searches contents of song for search string and returns matching artworks
* `GET /api/artworks/favorites` - favorites of current user
* `POST /api/artworks/favorite` - create new favorite
* `GET /api/artworks/galleries/:gallery_id/artworks` - artworks in gallery

### `galleries`
* `GET /api/galleries/:id` - shows a particular gallery
* `GET /api/galleries` - shows all galleries
* `POST /api/galleries` - creates a new gallery
* `DELETE /api/galleries` - deletes gallery
* `PATCH /api/galleries/:id` - edit gallery
* `GET /api/galleries/favorites` - custom route, shows favorites of current user

### `collected_artworks`
* `POST /api/collected_artworks/collect` - custom route, collect a new artwork from favorites
