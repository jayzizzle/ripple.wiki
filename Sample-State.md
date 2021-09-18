```js
{
  entities: {
    users: { 
      23: { 
        id: 23, 
        username: 'Miles Morales' 
      }
    },
    artists: {
      16: { 
        id: 16, 
        artist_name: 'Jay-Z' 
      },
      32: {
        id: 32,
        artist_name: 'Tinashe'
      } 
    },
    albums: {
      12: {
        id: 12,
        title: 'Graduation',
        albums.tracks = []
      }
    },
    playlists: {
      7: {
        id: 7,
        title: 'Throwbacks'
      }
    },
    follows: {
      3: {
        id: 3,
        artist_id: 17
      }
    }
  },
  ui: { modal: true/false },
  session: { currentUserId: 23 },
  errors: { login: ['Incorrect Username/Password'] }
}

```