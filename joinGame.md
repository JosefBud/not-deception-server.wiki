# joinGame

Expected request from frontend:

```json
{
  "event": {
    "type": "joinGame",
    "data": {
      "gameID": String,
      "username": String
    }
  }
}
```

Expected response from server:

```json
"event": {
  "type": "joinGame",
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