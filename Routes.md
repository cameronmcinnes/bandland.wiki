## Frontend Routes
* `/login`
* `/signup`
* `/feed` - music feed, homepage
* `/discover` - music discovery page
* `/fans/:userId/collection` - user music collection profile
* `/artists/artistId` - artist discography
* `/album/new` - create an album (should these be nested under artist)
* `/album/:albumId` - show an album
* `/album/:albumId/edit` - update an album

## API Endpoints
### `Users`
* `GET /api/users` - returns the user information for the User Search feature
* `POST /api/users` - sign up
### `Albums`
* `GET /api/albums` - returns relevant albums
* `GET /api/albums/:id` - returns album
* `POST /api/albums` - create an album
* `DELETE /api/albums/:id` - delete an album
### `Follows`
* `GET /api/follows` - create a follow
* `DELETE /api/follows` - delete a follow 