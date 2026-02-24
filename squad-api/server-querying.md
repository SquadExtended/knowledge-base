# Server Querying

Once authenticated, you can query the master server list using the EOS matchmaking endpoint. Unlike a simple GET request, the API uses a filtering system where you define query parameters in the request body.

**Endpoint**
```
https://api.epicgames.dev/matchmaking/v1/5dee4062a90b42cd98fcad618b6636c2/filter
```

### Basic Criteria
The `criteria` array allows you to filter servers by their attributes. To find all populated, licensed servers, you would use:

```json
{
  "criteria": [
    { "key": "attributes.PLAYERCOUNT_l", "op": "GREATER_THAN", "value": 0 },
    { "key": "attributes.LICENSEDSERVER_b", "op": "EQUAL", "value": true }
  ],
  "maxResults": 5000
}
```

Common attribute keys include `MAPNAME_s`, `GAMEMODE_s`, and `SERVERNAME_s`.


### Finding FireTeams
FireTeams (pre-game lobbies) are technically server sessions but are hidden from the main list. They can be found by querying for a specific combination of attributes:

```json
{
  "criteria": [
    { "key": "attributes.COOPSERVER_b", "op": "EQUAL", "value": true },
    { "key": "attributes.LICENSEDSERVER_b", "op": "EQUAL", "value": false },
    { "key": "attributes.__EOS_BLISTENING_b", "op": "EQUAL", "value": true }
  ]
}
```