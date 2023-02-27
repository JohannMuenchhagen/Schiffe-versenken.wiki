# API Documentation

This documentation is structured in such a way that a request is always shown with the corresponding answer. Each request and response is passed to a websocket in JSON format.

## Initialize game
**Request:** 
<br>
```
{
    Type: 'initialize Game'
}
```
**Response:** 
<br> If the request was successful:
```
{
    Message: 'Game successfully initialized',
    GameID: 1,
    PlayerID: 1
}
```
else:
```
{
    Error: 'Unable to initialize a game'
}
```

## Join a Game
**Request**
```
{
   Type: 'Join',
   GameID: 1
}
```
**Response**
<br> If the request was successful:
```
{
    Message: 'Join successful',
    PlayerID: 2
}
```
else:
```
{
    Error: 'Unable to Join',
    Description: 'Game doesn't exist'
}
```
or:
```
{
    Error: 'Unable to Join',
    Description: 'Maximum amount of players already reached'
}
```