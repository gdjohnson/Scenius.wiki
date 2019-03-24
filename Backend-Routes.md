## HTML
`GET` / StaticPagesController#root


## API Endpoints

#### Users
| Method | URL | Function |
| --- | --- | --- |
| `GET` | /api/users | Returning user list |
| `GET` | /api/users/:id | User show (i.e. profile)
| `POST` | /api/users | Creating new user |

#### Session
| Method | URL | Function |
| --- | --- | --- |
| `POST` | /api/session | Logging user in
| `DELETE` | /api/session | Logging user out

#### Tracks
| Method | URL | Function |
| --- | --- | --- |
| `GET` | /api/tracks | Returning track list (e.g. on `artist` or `album` show)
| `GET` | /api/tracks/:id | Track show (hosts `annotations`, `comments`)
| `POST` | /api/tracks | Adding track
| `PATCH` | /api/tracks/:id | Editing track
| `DELETE` | /api/tracks/:id | Deleting track

#### Album 
| Method | URL | Function |
| --- | --- | --- |
| `POST` | /api/albums/:id/ | Adding a new album
| `PATCH` | /api/albums/:id | Editing an album
| `GET` | /api/albums/:id | Album show 
| `GET` | /api/albums | Returning album list (e.g. on `artist` show)

#### Artist 
| Method | URL | Function |
| --- | --- | --- |
| `POST` | /api/artists/:id/ | Adding a new artist
| `PATCH` | /api/artists/:id | Editing an arist
| `GET` | /api/artists/:id | Artist show 
| `GET` | /api/artists | Returning artist list (e.g. under `genre` index)

#### Annotations
| Method | URL | Function |
| --- | --- | --- |
| `POST` | /api/annotations/:id/ | Adding a new annotation
| `PATCH` | /api/annotations/:id | Editing an annotation
| `GET` | /api/annotations/:id | Annotation show 
| `GET` | /api/annotations | Returning annotation list (e.g. on `user` profile)
| `DELETE` | /api/annotations/:id | Deleting an annotation

#### Annotations
| Method | URL | Function |
| --- | --- | --- |
| `POST` | /api/comments/:id/ | Adding a new comment
| `PATCH` | /api/comments/:id | Editing a comment
| `GET` | /api/comments/:id | Comment show 
| `GET` | /api/comments | Returning comment list (e.g. on owning `track` page)
| `DELETE` | /api/comments/:id | Deleting a comment

