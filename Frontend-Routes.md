# Frontend Routes

### Available at all times
* `/`
   * `Navbar`
      * `Searchbar`
   * `Feed`
   * `TopCommunities`
   * `Footer`
* `/:communityTitle`
   * `Navbar`
      * `Searchbar`
   * `Feed`
   * `Communitybar`
   * `About`
   * `Footer`
* `/:communityTitle/comments/:postId`
   * `Navbar`
      * `Searchbar`
   * `PostDisplay`
   * `CommentFeed`
   * `Footer`
* `/communities`
   * `Navbar`
      * `Searchbar`
   * `CommunitiesList`
   * `TopCommunities`
   * `BrowseCommunitiesAlphabet`
   * `Footer`

### Available when Logged out
* `/`
   * `loginModal`
      * `SessionForm`
   * `signupModal`
      * `SessionForm`

### Available when Logged In
* `/`
   * `CreatePostForm`
   * `HomeDesc`
      * `CreatePost`
      * `CreateCommunity`
* `/:communityTitle/comments/:postId`
   * `CommentForm`
