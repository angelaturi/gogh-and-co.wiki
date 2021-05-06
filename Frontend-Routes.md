## Organization for Frontend Components:
* Root
    * App
        * `NavSidebar`
            * `NavLinks`
            * `CurrentUserBlub`
        * [ Main Component ]
        * `Right Bar`

***

## Either:
* `/explore`
    * `Categories`
        * `Artists` - /category/artist
        * `Mediums` - /category/mediums
        * `Art Movements` - /category/art-movement
    * `Explore by time and color`
        * `Time` - /time - query string date = 1800
        * `Color - /color - query string col=GREEN
`    * `Collections`
        * 
    * `ArtworksIndex`
        * `ArtworkIndexItem`
* `/nearby`
    * `Visit`
    * `Browse`
        * `ArtworkIndexItem`
* `/profile`
    * `/favorites` 
    * `/galleries`
        * `ArtworkIndexItem`
* `/search`
    * `SearchBar`
    * `ArtworksIndex`
        * `ArtworkIndexItem`
* `/color`
    * `SearchBar`
    * `ArtworksIndex`
        * `ArtworkIndexItem`
* `/color`
    * `SearchBar`
    * `ArtworksIndex`
        * `ArtworkIndexItem`
## If logged in:
* `/`
* `/home`
* favorites
* galleries