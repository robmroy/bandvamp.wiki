```js
  {
    entities: {
      users: {
        1: {
          id: 1,
          username: "the_stones",
          bandName: "The Rolling Stones",
          imageUrl: "./img/users/user_1.jpg"
        },
        2: {
          id: 2,
          username: "redux",
          bandName: "Re: Ducks",
          imageUrl: "./img/users/user_2.jpg"
        }
      }
      albums: {
        1: {
          id: 1,
          bandId: 1,
          name: "Out of Our Heads",
          imageUrl: "./img/albums/album_1.jpg"
        }
        2: {
          id: 2,
          bandId: 1,
          name: "Let It Bleed",
          imageUrl: "./img/albums/album_2.jpg"
        },
        3: {
          id: 3,
          bandId: 2,
          name: "Unflappable",
          imageUrl: "./img/albums/album_3.jpg"
        }
      }
    songs: {
      1: {
        id: 1,
        albumId: 1,
        name: "Satisfaction"
      }
      2: {
        id: 2,
        albumId: 2,
        name: "Gimme Shelter"
      }
      3: {
        id: 3,
        albumId: 3,
        "Flagrant Fowl"
      }
    }
    ui: {
      loading: true/false
    },
    errors: {
      login: ["Invalid username/password combination"],
    }
    session: { currentUserId: 2}
  }
```