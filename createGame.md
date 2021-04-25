# createGame

Expected request from frontend:

```json
{
  "event": {
    "type": "createGame",
    "data": {
      "username": String
    }
  }
}
```

Expected response from server:

```json
"event": {
  "type": "createGame",
  "data": {
    "user": { 
      "userID": String,
      "username": String
    },
    "game": {
      "gameID": String,
      "host": String (userID),
      "users": Array (userIDs),
    }
  }
}
```