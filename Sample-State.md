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
        artistName: 'Jay-Z' 
      },
      32: {
        id: 32,
        artistName: 'Tinashe'
      } 
    },
    albums: {
      12: {
        id: 12,
        title: 'Graduation'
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
        artistId: 17
      }
    }
  },
  ui: { modal: true/false },
  session: { currentUserId: 23 },
  errors: { login: ['Incorrect Username/Password'] }
}

```