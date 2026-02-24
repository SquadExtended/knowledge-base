# Player Resolution

The server list only provides the *number* of players in a match, not who they are. To get a full player roster, you must perform a two-step lookup process.

### Step 1: Get Lobby Rosters
Every server in the matchmaking list has an `ADVERTISEDSESSIONID_s` attribute. This is the key to the lobby.

Query the lobby filter endpoint with a list of these session IDs. The API allows batching multiple IDs in one request using the `ANY_OF` operator.

**Endpoint**
```
https://api.epicgames.dev/lobby/v1/5dee4062a90b42cd98fcad618b6636c2/lobbies/filter
```

**Request Body**
```json
{
  "criteria": [
    {
      "key": "attributes.ADVERTISEDSESSIONID_s",
      "op": "ANY_OF",
      "value": ["Session:ID1", "Session:ID2", "Session:ID3"]
    }
  ]
}
```

The response will contain a list of sessions, each with a roster of `USERID_s` attributes. These are the players' EOS Product IDs.

### Step 2: Resolve EOS IDs to Steam Profiles
The EOS IDs are unique but anonymous. To link them to a player's Steam profile (and get their username), you must use the user search endpoint.

**Endpoint**
```
https://api.epicgames.dev/user/v9/product-users/search
```

**Request Body**
```json
{
  "productUserIds": ["EOS_ID_1", "EOS_ID_2", "EOS_ID_3"]
}
```
The response will contain a `productUsers` object where each key is an EOS ID. Inside, you can find the linked Steam account, which includes the `accountId` (Steam64 ID) and `displayName`.

Note that this endpoint has a hard limit of 127 IDs per request, so you must batch your queries.
