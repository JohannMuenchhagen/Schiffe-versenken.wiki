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

## Set ships
Each player has the following types of ships:
* Battleship
* Destroyer
* Corvettes
* Submarine

Each ship needs a starting and an end position. Each position is provided as a tuple `(column, row)`. <br> Each ships has a maximum amount of placements. The amounts are:
* 1 Battleship
* 2 Destroyer
* 3 Corvettes
* 4 Submarines

**Request:**
```
{
    Type: 'Set',
    GameID: 1,
    PlayerID: 1,
    Ships: {
           Battleship: {
                       Startingposition: (0,0),
                       Endposition: (0,4)
                      },
           Destroyer: {
                       Startingposition: (1,0),
                       Endposition: (1,3)
                      },
           Destroyer: {
                       Startingposition: (2,0),
                       Endposition: (2,3)
                      },
           Corvettes: {
                       Startingposition: (3,0),
                       Endposition: (5,0)
                      },
           Corvettes: {
                       Startingposition: (3,0),
                       Endposition: (3,2)
                      },
           Corvettes: {
                       Startingposition: (8,0),
                       Endposition: (8,2)
                      },
           Submarine: {
                       Startingposition: (1,6),
                       Endposition: (1,7)
                      },
           Submarine: {
                       Startingposition: (2,6),
                       Endposition: (2,7)
                      },
           Submarine: {
                       Startingposition: (3,6),
                       Endposition: (3,7)
                       },
            Submarine: {
                       Startingposition: (4,6),
                       Endposition: (4,7)
                       }
            }
}
```
**Response**
The response is dynamically generated. This means if an error is raised this will be displayed in the response next to the successfully placed ones.
```
{
    GameID: 1,
    Success: {
              Message: 'Battleship successfully placed',
              Message: 'Destroyer successfully placed',
              Message: 'Destroyer successfully placed',
              Message: 'Corvettes successfully placed',
              Message: 'Corvettes successfully placed',
              Message: 'Corvettes successfully placed',
              Message: 'Submarine successfully placed',
              Message: 'Submarine successfully placed'
              },
     Error: {
              Error: 'Unable to place Submarine',
              Error: 'Unable to place Submarine'
            }
}
```