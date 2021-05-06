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
* `/profile`
    * `/favorites`
       * `FavoriteIndex`
     * `/favorites/favoriteId`
       * `FavoriteDetails`
    * `/galleries`
       * `GalleryIndex`
    * `/galleries/galleryId`
       * `GalleryDetails`
    * `/galleries/new`
       * `GalleryForm`
    * `/galleries/edit`
       * `GalleryForm`
* `/search`
    * `SearchBar`

## If logged in:
* `/`
* `/home`
* favorites
* galleries