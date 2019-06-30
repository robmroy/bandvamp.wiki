# frontend routes

## Frontend Routes 
+ `/login`
+ `/signup`
+ `/band/:band_id` - band page 
+ `/album/:album_id` - album page 

# backend routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users/:user_id` - returns the user and/or band information (including albums)
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `search`
+ GET `api/search` - returns bands, albums, and songs based on user input

### `albums`
+ GET `api/albums/:band_id` - returns all albums for a given band
+ POST `api/albums` - posts data for a new album
+ PATCH `api/album` - updates data for an existing album

### `songs`
+ POST `api/songs` - posts data for a new song