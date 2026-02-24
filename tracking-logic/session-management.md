# Session Management

When tracking players by polling an API, you only get snapshots of data. To build an accurate history, you need rules to define what constitutes a "session."

### Session Definition
A player's session begins the first time they are seen in a server poll. The session continues as long as they are seen in subsequent polls.

**Session Gaps**
A session is considered "ended" under two conditions:
1.  **Departure:** The player is no longer present in any server poll.
2.  **Timeout:** The time between two consecutive sightings of a player exceeds **X time**. This handles cases where a tracker might go down or a player's connection is unstable. If they reappear after this gap, it is treated as a new session.

### The Minimum Floor
If a player is only seen in a single poll before disappearing, we cannot know how long they were actually in the server. To prevent their playtime from being zero, we assign a "minimum floor" duration, typically **15 minutes**. This credits them for the time they were likely active between tracker cycles.

This logic allows for the aggregation of playtime by map, by server, and over time, providing a more accurate picture than simple point-in-time data would allow.