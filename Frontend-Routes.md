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
* `/profile`
    * `/favorites` 
    * `/galleries`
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