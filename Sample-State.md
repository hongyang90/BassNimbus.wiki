```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "songlover10",
        email: 'mixmaster@gmail.com'
        authoredTrackIds: [22, 4],
        authoredPlaylistIds: [4,7],
        authoredAlbumIds: [],
        authoredCommentIds: [1, 3],
        likedTrackIds: [1],
        followersIds: [1,2,3],
        repostsIds: [5],
        imgUrl: ""
      },
      2: {
        id: 2,
        username: "hunter12",
        email: 'somethingweird@email.com'
        authoredTrackIds: [1],
        authoredPlaylistIds: [],
        authoredAlbumIds: [],
        authoredCommentIds: [33],
        likedTrackIds: [1,6,7],
        followersIds: [1],
        repostsIds: [23,4],
        imgUrl: ""
      }
    },
    tracks: {
      1: {
        id: 1,
        title: "Get a Job",
        artistId: 2,
        likeIds: [1, 25],
        playlistIds: [],
        albumId: 3,
        genreId: [3,6],
        commentIds: [],
        repostIds: [6],
        imgUrl: ""
      },
      2: {
        id: 2,
        title: "Droppin Dimes",
        artistId: 4,
        likeIds: [3, 6],
        playlistIds: [4, 7, 8],
        albumId: 5,
        genreId: [2],
        commentIds: [33],
        repostIds: [],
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
    },
    playlists: {
      4: {
        id: 4,
        title: "Deep House",
        trackIds: [6,8,99],
        likeIds: [],
        authorId: 5,
        repostIds: [5,6,7],
        imgUrl: ""
      },
      55: {
        id: 55,
        title: "Hip Hop",
        trackIds: [66, 77, 88, 432],
        likeIds: [54],
        authorId: 3,
        repostIds: [7],
        imgUrl: ""
      },
    },
    albums: {
      7: {
        id: 7,
        title: "The Revival",
        trackIds: [69],
        likeIds: [4],
        authorId: 5,
        repostIds: [5,7],
        imgUrl: ""
      },
      9: {
        id: 55,
        title: "Next",
        trackIds: [66, 77, 88, 432],
        likeIds: [4],
        authorId: 3,
        repostIds: [7],
        imgUrl: ""
      },
    },
    likes: {
      43: {
        id: 43,
        userId: 4,
        albumId: 5,
        trackId: ,
        playlistId: ,
      },
      53: {
        id: 53,
        userId: 65,
        albumId: ,
        trackId: 3,
        playlistId: ,
      },
    genres: {
      3: {
        id: 43,
        category: "Chill Vibes",
        albumId: 5,
        trackId: ,
        playlistId: ,
      }
    },
    followers: {
      3: {
        id: 43,
        artist_id: 6
      }
    },
    reposts: {
      65: {
        id: 65,
        user_id: 8,
        trackId: 6,
        albumId: ,
        playlistId: 
      }
    },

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