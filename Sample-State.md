``` Javascript

{
  entities: {
    users: {
      1: {
        id: 1,
        username: "",       
      },
      2: {
        id: 2,
        username: "blue_toucan",
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    },
    posts: {
      1: {
        id: 1,
        title: "",
        body: "",
        media: ,
        link: ,
        poster_id: 1,
        community_id: 1
      },
      2: {
        id: 2,
        title: "",
        body: "",
        media: ,
        link: ,
        poster_id: 1,
        community_id: 1
      },
      3: {
        id: 3,
        title: "",
        body: "",
        media: ,
        link: ,
        poster_id: 1,
        community_id: 1
      },
      4: {
        id: 4,
        title: "",
        body: "",
        media: ,
        link: ,
        poster_id: 1,
        community_id: 1
      }
    },
    comments: {
      1: {

      }
    },
    votes: {
      1: {

      }
    },
    saves: {
      1: {

      }
    },
    follows: {
      1: {
        id: 1,
        user_id: 1,
        community_id: 1
      }
    },
    communities: {
      1: {
        id: 1,
        sub: "Derpy Animals",
        about: "Anything and everything about derpy animals!"
      }
    }
  },
  errors: {
    login: ["Incorrect username/password combination"],
    postForm: ["Post title cannot be blank"],
    commentForm: ["Comment content cannot be blank"],
    communityForm: ["Community sub and about cannot be blank"],
  },
  session: { currentUserId: 25 }
}