# API Documentation

This documentation is structured in such a way that a request is always shown with the corresponding answer. Each request and response is passed to a websocket in JSON format. Below are sample requests with the possible answers.

## Initialize game
**Request:** 
<br>
```
{
 "Type": "initialize Game"
}
```
**Response:** 
<br> If the request was successful:
```
{
 "Message": "Game successfully initialized",
 "GameID": 1,
 "PlayerID": 1
}
```
else:
```
{
 "Error": "Unable to initialize a game"
}
```

## Join a Game
**Request**
```
{
 "Type": "Join",
 "GameID": 1
}
```
**Response**
<br> If the request was successful:
```
{
 "Message": "Join successful",
 "PlayerID": 2
}
```
```
{
 "Message":"Player 2 joined"
}
```
or:
```
{
 "Message": "Game successfully loaded",
 "PlayerID": 1
}
```
else:
```
{
 "Error": "Unable to Join",
 "Description": "Game doesn't exist"
}
```
or:
```
{
 "Error": "Unable to Join",
 "Description": "Maximum amount of players already reached"
}
```

## Set ships
Each player has the following types of ships:
* Battleship
* Destroyer
* Corvettes
* Submarine

Each ship needs a starting and an end position. Each position is provided as a tuple `(column, row)`. <br> Each ships has a maximum amount of placements. The amounts are:
* 1 Battleship
* 2 Corvettes 
* 3 Destroyer
* 4 Submarines

**Request:**
```
{
 "Type": "Set",
 "GameID": 1,
 "PlayerID": 1,
 "Ships": {
   Battleship: [[[0,0],[0,4]]],
   Corvettes: [[[1,0],[1,3]],[[2,0],[2,3]]],
   Destroyer: [[[3,0],[3,2]],[[4,0],[4,2]],[[5,0],[5,2]]],
   Submarine: [[[6,0],[6,1]],[[6,2],[6,3]],[[6,4],[6,5]],[[6,6],[6,7]]] 
     
}
```
**Response**
The response is dynamically generated. This means if an error is raised this will be displayed in the response next to the successfully placed ones.
```
{
    "GameID": 1,
    "Success": {
              "Battleship": "Battleship successfully placed",
              "Destroyer1": "Destroyer successfully placed",
              "Destroyer2": "Destroyer successfully placed",
              "Corvettes1": "Corvettes successfully placed",
              "Corvettes2": "Corvettes successfully placed",
              "Corvettes3": "Corvettes successfully placed",
              "Submarine1": "Submarine successfully placed",
              "Submarine2": "Submarine successfully placed"
              },
     "Fail": {
              "Submarine3": "The ship length does not meet the specification of 2",
              "Submarine4": "Maximum amount placed"
            }
}
```

## Move
Each move needs 2 coordinates, column and row as a tuple. ``(column, row)``

**Request:**
```
{
 "Type": "Move",
 "GameID": 1,
 "PlayerID": 1,
 "Coordinates": (1,1)
}
```
**Response:**
<br>
`{"Message": "Hit"}` <br>
`{"Message": "Miss"}`<br>
`{"Message": "Destroyed", "Type": "Battleship"}`<br>
`{"Error": "Move already played"}`<br>
`{"Error": "Wrong player"}`

## Win
This is only a response if a player wins the game.
`{"Message": "Player 1 wins the game"}`

## Player left
`{"Message": "Player left"}`