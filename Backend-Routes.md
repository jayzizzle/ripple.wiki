## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users` - returns the user's playlists, followed artists, and liked albums/tracks
* `POST /api/users` - sign up
* `PATCH /api/users/userId` - update user info



### `playlists`
* `GET /api/playlists` - return playlists
* `POST /api/playlists` - create new playlists
* `UPDATE /api/playlists/playlistId` - edit playlists
* `DELETE /api/playlists/playlistId` - remove playlists

### `albums`
* `GET /api/albums` - return albums

### `tracks`
* `GET /api/tracks` - return tracks

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `follows`
* `POST /api/follows` - follow an artist
* `DELETE /api/follows` - unfollow an artist

### `likes`
* `POST /api/likes` - like a track
* `DELETE /api/likes` - unlike a track