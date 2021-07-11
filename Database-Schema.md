# Schema

## users

| name            | type   | details       |
|-----------------|--------|---------------|
| id              | int    | pk, increment |
| email           | string | not null      |
| username        | int    | not null      |
| hashed_password | string | not null      |

## vibes

| name    | type   | details                   |
|---------|--------|---------------------------|
| id      | int    | pk, increment             |
| name    | string | not null                  |
| user_id | int    | not null, F_KEY(users.id) |


## songs

| name              | type   | details       |
|-------------------|--------|---------------|
| id                | int    | pk, increment |
| name              | string | not null      |
| artist            | string | not null      |
| album_name        | string |               |
| artist_spotify_id | string | not null      |
| song_spotify_id   | string | not null      |
| danceability      | float  | not null      |
| energy            | float  | not null      |
| key               | int    | not null      |
| mode              | int    | not null      |
| valence           | float  | not null      |
| tempo             | float  | not null      |
| link              | string | not null      |
| image             | string | not null      |

## vibe_members

| name    | type | details             |
|---------|------|---------------------|
| vibe_id | int  | pk, F_KEY(vibes.id) |
| song_id | int  | pk, F_KEY(songs.id) |