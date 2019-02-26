```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "songlover10",
        email: 'email@email.com'
        authoredTrackIds: [22, 4],
        authoredCommentIds: [1, 3],
        imgUrl: ""
      },
      2: {
        id: 2,
        username: "hunter12",
        email: 'something@email.com'
        authoredTrackIds: [1],
        authoredCommentIds: [33],
        imgUrl: ""
      }
    },
    tracks: {
      1: {
        id: 1,
        title: "Get a Job",
        artistId: 2,
        commentIds: [],
        imgUrl: ""
      },
      2: {
        id: 2,
        title: "Droppin Dimes",
        artistId: 4,
        commentIds: [33],
        imgUrl: ""
      },
    },
    comments: {
      12: {
        id: 12,
        title: "Amazing Song",
        trackId: 6,
        postId: 5,
        authorId: 5,
        commentIds: [33],

      },
      33: {
        id: 33,
        title: "Wow!!",
        trackId: 2,
        postId: ,
        authorId: 6,
        commentIds: [],
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    uploadSong: ["Track title cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```