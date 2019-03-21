## Database Schema

### Users

| column name | data type | details |
|-------------|-----------|---------|
id | integer | not null, primary key 
username | string | not null, indexed
email | string | not null, indexed, unique
password_digest	| string |not null
session_token |string | not null, indexed, unique
created_at | datetime | not null
updated_at | datetime |not null
+ index on username, unique: true
+ index on session_token, unique: true

### Tracks
| column name | data type | details |
|-------------|-----------|---------|
id | integer |not null, primary key
title | string | not null
lyrics | text | not null
poster_id | integer | not null, indexed, foreign key
album_id | integer | not null, indexed, foreign key
artist_id | integer | not null, indexed, foreign key
producer_id | integer | foreign key
created_at | datetime | not null
updated_at | datetime | not null
+ track year and artwork url come from relevant `album` association 
+ artist_id is independent of album artist_id insofar as albums can have multiple contributing artists
+ poster_id references the `user` responsible for adding the track to the database
+ album_id references the `album` the track belongs to
+ artist_id and producer_id reference the `artists` the track belongs to
+ index on author_id, album_id, artist_id

### Albums
| column name | data type | details |
|-------------|-----------|---------|
id | integer | not null, primary key
title | string | not null, indexed
artist_id | integer | not null, indexed, foreign key
year | integer | not null, foreign key
artwork_url | url | 
created_at | datetime | not null
updated_at | datetime | not null
+ artist_id references the `artist` associated with the album
+ index on title, artist_id

### Artists
| column name | data type | details |
|-------------|-----------|---------|
id | integer | not null, primary key
name | string | not null, indexed
image_url | url | 
created_at | datetime | not null
updated_at | datetime | not null
+ index on artist name

### Annotations
| column name | data type | details |
|-------------|-----------|---------|
id | integer | not null, primary key
body | text | not null
line | integer | not null
track_id | integer | not null, indexed, foreign_key
user_id | integer | not null, indexed, foreign_key
created_at | datetime | not null
updated_at | datetime | not null
+ user_id references the annotation's authoring `user`
+ 'line' references the specific text fragment annotated, of a length and location chosen by the annotation user; the line is designated with an a-href wrapper and id  
+ index on track_id

### Comments
| column name | data type | details |
|-------------|-----------|---------|
id | integer | not null, primary key
title | string | not null
body | text | not null
user_id | integer | not null, indexed
track_id | integer | not null, indexed
created_at | datetime | not null
updated_at | datetime | not null
+ index on user_id