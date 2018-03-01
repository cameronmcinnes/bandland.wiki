## Tables
* Artists
  * `has_many albums`
  * `has_many tracks` through `albums`
  * `has_many followings`
  * `has_many followers` through `followings~
* Users
  * `has_many downloaded_songs`
  * `has_many followings`
  * `has_many followed_artists` through `followings`
* Albums
  * `belongs_to artist`
  * `has_many tracks`
* Tracks
  * `belongs_to album`
* Followings
  * columns
    * `artist_id`
    * `follower_id`