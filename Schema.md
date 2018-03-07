## Tables
* Users
  * `username`
  * `email`
  * `password_digest`
  * `session_token`
  * `location` 
  * `description`
  * `own_site_url`
  * paperclip
    * `banner_img_url`
    * `profile_img_url` 
* Bands
  * DB columns
    * `name`
    * `email`
    * `profile_img_url` 
    * `banner_img_url`
    * `location` 
  * associations
    * `has_many albums`
    * `has_many tracks` through `albums`
    * `has_many followings`
    * `has_many followers` through `followings~
* Fans
  * DB columns
    * `username`
    * `password_digest`
    * `session_token` 
    * `profile_img_url`
  * associations
    * `has_many downloaded_songs`
    * `has_many followings`
    * `has_many followed_artists` through `followings`
* Albums
  * DB columns
    * `title`
    * `cover_img_url`
    * `price`
    * `description` (text)
    * `genre` (not needed if tagging's bonus)
  * associations
    * `belongs_to artist`
    * `has_many tracks`
* Tracks
   * DB columns
     * `title`
     * `ord` 
     * `duration`
     * `track_audio_url` (how will i store tracks?)
   * associations
     * `belongs_to album`
## Bonus
* Followings
  * DB columns
    * `artist_id`
    * `follower_id`
* Taggings
  * DB columns
    * tag_name
    * tagged_id
* Separate Bands and Fans user functionality