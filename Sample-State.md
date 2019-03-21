````
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "bryan_ferry",
        annotation_ids: [1, 16],
        comment_ids: [],
        track_ids: [2]
      },
      2: {
        id: 2,
        username: "andyMackay1",
        annotation_ids: [2, 3],
        comment_ids: [6, 7],
        track_ids: [1]
      },
      3: {
        id: 3,
        username: "brian_3n0",
        annotation_ids: [12],
        comment_ids: [],
        track_ids: []
      }
    },
    annotations: {
      1: {
        id: 1,
        body: .....,
        line: 14,
        track_id: 1, 
        user_id: 1,
        artwork_url: '/folder/file'
      },
      2: {
        id: 2,
        body: .....,
        line: 3,
        track_id: 1, 
        user_id: 2,
        artwork_url: '/folder/file'
      },
      3: {
        id: 3,
        body: .....,
        line: 12,
        track_id: 2, 
        user_id: 2,
        artwork_url: '/folder/file'
      },
    }
    comments: {
      1: {
        id: 1,
        title: "Terrible info here",
        body: .....,
        track_id: 4, 
        user_id: 5,
      },
      2: {
        id: 2,
        title: "Actually it's spelled 'Belle + Sebastian', not 'Belle & Sebastian'",
        body: .....,
        track_id: 12, 
        user_id: 9,
      },
    }
  },
    tracks: {
      1: {
        id: 1,
        title: "More Than This",
        lyrics: .....,
        album_id: 2,
        poster_id: 2, 
        artist_id: 3, 
        producer_id: 6,
        annotations: [1, 2],
        comments: [7, 13]
      },
      2: {
        id: 2,
        title: "Midnight Hour",
        lyrics: .....,
        album_id: 1,
        poster_id: 1,
        artist_id: 3,
        producer_id: null,
        annotations: [3],
        comments: [8, 12]
      }
    }
    albums: {
      1: {
        id: 1,
        title: "Flesh + Blood",
        year: 1980,
        artist_id: 3, 
        artwork_url: '/folder/file',
        tracks: [2, 4, 17, 34]
      },
      2: {
        id: 2,
        title: "Avalon",
        year: 1982, 
        artist_id: 3,
        artwork_url: '/folder/file2'
        tracks: [1, 3, 5, 6, 7, 9, 11]
      }
    }
  },
    artists: {
      3: {
        id: 3,
        name: "Roxy Music",
        image_url: '/folder/file',
        albums: [1, 2]
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    commentForm: ["Comment body cannot be blank"],
    trackForm: ["Track lyrics cannot be blank"],
  },
  session: { currentUserId: 3 }
}
````