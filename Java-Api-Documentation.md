# Gamestorage
The Tomcat server with the java application starts on port 8080.

## Save Game
To save a game call `http://localhost:8080/game/save`.
### Request
The request get only a httpStatus as a response.
The RequestBody must contain a gameId and the total game information as a string:
`{
    "spielId":"1234",
    "json":"all game information that schould be stored"
}`

## Load Game
To load a game call `http://localhost:8080/game/get`
### Request
The RequestHeaders must contain a gameId as a string:

### Response
The response is a String with the game information

## Get all GameIds
To get all GameIds call `http://localhost:8080/game/getgamenumbers`
### Request
The request must not contain any additional headers.

### Response
The response is an Array with all GameIds as Strings.