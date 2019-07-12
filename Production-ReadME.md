# Bandvamp 

Bandvamp, a bandcamp clone, is a music application that allows users to share original work. 

[Live Demo](https://bandvamp.herokuapp.com)

## Technologies
* Backend: Rails/ActiveRecord/PostgreSQL
* Frontend: React/Redux


## Features
* Secure user authentication using BCrypt
* Once logged in, users can create albums and upload audio and artwork.

One challenge I encountered in constructing the app was how exactly to handle the submission of an album with song tracks. The issue was that each song needs an album_id pointing to the album, and the album must first be entered into the database (in order to be assigned an id). Additionally, after saving the album's songs to database (and thus assigning song-url's via ActiveStorage), I wanted to immediately dispatch a single action updating the album's slice of state, in which I included the songs and song-url's. 
In order to perform an action ('finalCallback', say) after all songs were created, I let my thunk action createSong take in a second argument of a success callback, and defined a recursive function 

```
const createTracks = (tracks, finalCallback, dispatch) => {
    if (tracks.length == 0){finalCallback();}
    else {let track = tracks.pop();
      createSong(track,()=>createTracks(tracks, finalCallback, dispatch))(dispatch);}
  }
  ```

In my createAlbum(album, tracks) function, upon success of my postAlbum ajax call I invoked createTracks(tracks) with finalCallback of dispatching the extended album action. 