## Organization for Frontend Components:
* Root
    * App
        * `NavSidebar`
            * `NavLinks`
        * [ Main Component ]

***

## Either:
* `/explore`
    * `ArtworkIndex`
        * `ArtworkIndexItem`
* `/artworks/artworkId`
   * `ArtworkDetails`
* `/nearby`

* `/favorites`
    * `FavoritesIndex`
    * `/favorites/galleries/:id`
        * `FavoriteGallery`
* `/galleries/galleryId`
    * `GalleryDetails`
* `/galleries/new`
    * `GalleryForm`
* `/galleries/edit`
    * `GalleryForm`
* `/search/:word`
    * `SearchBar`
* `/search/:word/artworkId`
    * `ArtworkIndexItem`

## If logged in:
* `/`(exact)
    * Redirects to `/home`
* `/home`