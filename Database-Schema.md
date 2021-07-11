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




## vibe_members