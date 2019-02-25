## Component Hierarchy

* Root
  * App
     * Navbar
     * Current Page Component
     * AudioPlayer

## Splash Page
  * route ```/```
  * ```SongIndex```
      * ```SongIndexItem```

## Login/Signup
  * route: ```/login``` 
     * ```Session Form```
  * route: ```/signup```
     * ```Session Form```
 
## Users
   * route: ```/users/:id```
      * ```UserShow```
   * route: ```/users/:id/songs```
      * ```UserSongIndex```
         * ```UserSongIndexItem```
   * route: ```/discover```
      * ```SongIndexItem```

## Songs
  * route: ```/songs/:id```
     * ```SongShow```
     * ```CommentsContainer```
        * ```CommentsForm```
        * ```CommentsIndexItem```
  * route: ```/songs/upload```
     * ```Song Form```
  * route: ```/songs/:id/edit```
     * ```Song Form```
  


   

