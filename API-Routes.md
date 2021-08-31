
    * all requests in and out of app will be accessed via an API route

## user
### "api/user/"
    * accessed internally
    * used to manage session and handle auth

## vibes
### "api/vibes/"
    * accessed by user
    * allows to keep track of their current Vibes/Lists
    * get - post - patch - delete

## songs
### "api/songs/"
    * accessed internally
    * for song link, image and Spotify "audio features" information

## relations
### 'api/relations/
    * accessed internally to create song relationships
    * a relationship is created to show that a song belongs to a certain list
    * get - post - delete

