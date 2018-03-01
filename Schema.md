## Tables
* Artists
* * has_many albums
* * has_many tracks through albums
* Users
* * has
* Albums
* * belongs_to artist
* * has_many tracks
* Tracks
* * belongs_to album