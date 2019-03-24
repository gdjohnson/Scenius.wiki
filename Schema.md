## Database Schema

### Users

| column name | data type | details |
|-------------|-----------|---------|
id | integer | primary key 
username | string | null false, indexed
email | string | null false, indexed, unique
password_digest	| string | null false
session_token |string | null false, indexed, unique
created_at | datetime | 
updated_at | datetime | 
+ index on username, unique: true
+ index on session_token, unique: true

### Tracks
| column name | data type | details |
|-------------|-----------|---------|
id | integer | null false, primary key
title | string | null false
lyrics | text | null false
poster_id | integer | null false, indexed, foreign key
album_id | integer | null false, indexed, foreign key
artist_id | integer | null false, indexed, foreign key
genre_tag | integer | null false
producer_id | integer | foreign key
writer_id | integer | foreign_key
audio_link | string | 
created_at | datetime |
updated_at | datetime | 
+ track year and artwork url come from relevant `album` association 
+ artist_id is independent of album artist_id insofar as albums can have multiple contributing artists
+ poster_id references the `user` responsible for adding the track to the database
+ album_id references the `album` the track belongs to
+ artist_id and producer_id reference the `artists` the track belongs to
+ index on author_id, album_id, artist_id

### Albums
| column name | data type | details |
|-------------|-----------|---------|
id | integer | primary key
title | string | null false, indexed
artist_id | integer | null false, indexed, foreign key
year | integer | null false, foreign key
artwork_url | url | 
created_at | datetime | 
updated_at | datetime | 
+ image_url allows null, so that an album can be easily added from title + year alone in a New Track form; cover art can be added later
+ artist_id references the `artist` associated with the album; automatically added from New Track form
+ index on title, artist_id

### Artists
| column name | data type | details |
|-------------|-----------|---------|
id | integer | primary key
name | string | null false, indexed
image_url | url | 
created_at | datetime | 
updated_at | datetime |
+ index on artist name

### Annotations
| column name | data type | details |
|-------------|-----------|---------|
id | integer | primary key
body | text | null false
line | integer | not null
track_id | integer | null false, indexed, foreign_key
user_id | integer | null false, indexed, foreign_key
created_at | datetime | 
updated_at | datetime | 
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