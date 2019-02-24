# Routes

## HTML
* GET ```/``` StaticPagesController#root

## API Endpoints
### Session
* POST ```/api/session``` -login
* DELETE ```/api/session``` -logout

## User
* POST ```/api/users``` - signup
* GET ```/api/users/:id``` - find a single user (user show page)

## Songs
* POST ```/api/songs```- upload(create) a song
* DELETE ```/api/songs/:id``` - remove a song
* GET ```/api/songs/:id```- find a specific song
* GET ```/api/songs``` - fetch all songs (for search)
* PATCH ```/api/songs/:id```- edit a song

## Comments
* POST ```/api/songs/:id/comments``` - create a comment on a song
* DELETE ```/api/comments```- delete a comment


