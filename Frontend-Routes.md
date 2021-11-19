# Frontend Routes

### Available at all times
* `/`
   * `Navbar`
      * `Searchbar`
   * `Feed`
   * `TopCommunities`
   * `Footer`
* `/r/:communityTitle`
   * `Navbar`
      * `Searchbar`
   * `Feed`
   * `Communitybar`
   * `About`
* `/r/:communityTitle/comments/:postId`
   * `Navbar`
      * `Searchbar`
   * `PostDisplay`
   * `CommentFeed`
* `/subreddits/leaderboard`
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
* `/r/:communityTitle/comments/:postId`
   * `CommentForm`
