# Lobby Emulation

Squad uses the Steam Lobby system to initiate connections. To bypass the in-game browser and force a connection to a specific server (especially an empty one), you can create a "synthetic" Steam lobby that points directly to an EOS session.

### Creating the Bridge
This is done using a headless Steam client like `steamworks.js`. The process involves creating a standard P2P lobby and then populating its metadata with a specific set of keys that the Squad client looks for on launch.

The most important key is `RedpointEOSRoomId_s`, which tells the game's Redpoint plugin which EOS session to connect to.

### Required Metadata
The following key-value pairs must be set on the lobby object:
*   `buildid`: The current game build version (e.g., `"527317"`).
*   `CONMETHOD`: `"P2P"`
*   `SESSIONFLAGS`: `"227"`
*   `OWNINGNAME`: Your application's name (e.g., `"SquadExtended"`).
*   `RedpointEOSRoomId_s`: Must be in the format `"Session:[TargetServerID]"`.
*   `RedpointEOSRoomNamespace_s`: `"Synthetic"`

### The Connection Link
Once the lobby is created with this metadata, it generates a standard Steam connection URI. This link, when opened by a user with Squad installed, will launch the game and connect directly to the server specified in the metadata.

**Format:** `steam://joinlobby/393380/[LobbyID]`