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
* `GET /api/songs/search` - custom route, used with query string - searches contents of song for search string and returns matching artworks
* `GET /api/artworks/favorites` - custom route, favorites of current user
* `POST /api/artworks/favorite` - custom route, create new favorite
* `GET /api/artworks/galleries` - custom route, artworks in gallery

### `galleries`
* `GET /api/galleries/:id` - shows a particular gallery
* `POST /api/galleries` - creates a new gallery
* `DELETE /api/galleries` - deletes gallery
* `PATCH /api/galleries/:id` - edit gallery
* `GET /api/galleries/favorites` - custom route, shows favorites of current user

### `collected_artworks`
* `POST /api/collected_artworks/collect` - collect a new artwork from favorites
