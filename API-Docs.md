# API Documentation

This documentation is structured in such a way that a request is always shown with the corresponding answer. Each request and response is passed to a websocket in JSON format.

## Initialize game
 Request: <br>
`{`<br> `   Type: 'initialize'`<br>`}` <br>
Response: <br>
`{`<br>
`   Message: 'Game successfully initialized';`<br>
`   GameID: 1;`<br>
`   PlayerID: 1;`<br>
`}`