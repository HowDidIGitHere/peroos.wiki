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
* `/:communityTitle/comments/:postId`
   * `Navbar`
      * `Searchbar`
   * `PostDisplay`
   * `CommentFeed`
* `/communities`
   * `Navbar`
      * `Searchbar`
   * `CommunitiesList`
   * `TopCommunities`
   * `BrowseCommunitiesAlphabet`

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
