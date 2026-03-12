# Important Managers

DSMOO provides several **Managers** that handle core server systems such as players, stages, events, bans, recordings, and game modes.

These managers can be **injected into your plugin through dependency injection**, just like `ILogger` or `EventManager`.

Example:

```csharp
public class ExampleManager(EventManager eventManager, PlayerManager playerManager, ILogger logger) : Manager
{
    public override void Initialize()
    {
        eventManager.OnPlayerJoined.Subscribe(OnPlayerJoined);
    }

    private void OnPlayerJoined(PlayerJoinedEventArgs args)
    {
        foreach (var player in playerManager.RealPlayers)
        {
            logger.Info(player.Name);
        }
    }
}
```

Below are the most important managers you may want to use when creating plugins.

---

# EventManager

The `EventManager` is one of the **most important managers** in the framework.

It provides access to all events that happen on the server.  
Plugins can **subscribe to these events to react to gameplay actions**.

Examples of events include:

- Players joining
- Players switching stages
- Players performing actions
- Packets being received
- Game start / end events

Example:

```csharp
public class ExampleManager(EventManager eventManager, ILogger logger) : Manager
{
    public override void Initialize()
    {
        eventManager.OnPlayerJoined.Subscribe(OnPlayerJoined);
    }

    private void OnPlayerJoined(PlayerJoinedEventArgs args)
    {
        logger.Info($"{args.Player.Name} joined the server");
    }
}
```

> 💡 **Tip**  
> Most plugins interact with the server primarily through events.

---

# PlayerManager

The `PlayerManager` keeps track of **all players currently known to the server**.

Useful properties include:

- `Players` → all players including dummy players
- `RealPlayers` → only real connected players
- `PlayerCount` → number of unique connected players

Example:

```csharp
public class ExampleManager(PlayerManager playerManager, ILogger logger) : Manager
{
    public override void Initialize()
    {
        foreach (var player in playerManager.RealPlayers)
        {
            logger.Info(player.Name);
        }
    }
}
```

## Searching for Players

`PlayerManager` also provides a powerful **player search system** used by commands.

```csharp
var result = playerManager.SearchForPlayers(["Mario"]);

foreach (var player in result.Players)
{
    logger.Info(player.Name);
}
```

The search result contains:

- `Players` → players that matched
- `FailedToFind` → inputs that matched no players
- `MultipleMatches` → inputs that matched multiple players

This is often used together with command helpers to format messages.

---

# StageManager

The `StageManager` provides information about **game stages, kingdoms, and map data**.

It can be used to:

- convert stage aliases to real stage names
- find warp connections between stages
- determine map positions
- access kingdom information

Example:

```csharp
public class ExampleManager(StageManager stageManager, ILogger logger) : Manager
{
    public override void Initialize()
    {
        var stage = stageManager.GetStageFromInput("cascade");

        logger.Info(stage ?? "Stage not found");
    }
}
```

Example: finding a warp connection between stages.

```csharp
var warp = stageManager.GetConnection("CapWorldHomeStage", "CapWorldTowerStage");
```

---

# BanManager

The `BanManager` handles **bans for players and gameplay elements**.

It supports banning:

- Player profiles
- IP addresses
- Stages
- Game modes
- Captures

Example: banning a player.

```csharp
public class ExampleManager(BanManager banManager) : Manager
{
    public void Ban(IPlayer player)
    {
        banManager.BanPlayer(player);
    }
}
```

Example: checking if a player is banned.

```csharp
if (banManager.IsPlayerBanned(player))
{
    logger.Info("Player is banned");
}
```

The manager automatically stores bans in a **config file**.

---

# GameModeManager

The `GameModeManager` handles **custom game modes and hint systems**.

It is responsible for:

- starting games
- managing stage presets
- managing hint presets
- loading game implementations

Example: starting a game.

```csharp
var game = gameModeManager.StartGame(
    "hideandseek",
    "*",
    "cascade",
    "default"
);
```

The manager will:

1. resolve players
2. load the stage configuration
3. create the game instance
4. start the game

---

# DummyManager

The `DummyManager` allows plugins to create **dummy players (bots)**.

These are often used for:

- recordings
- replays
- scripted gameplay

Example:

```csharp
var dummy = await dummyManager.CreateDummy("ReplayBot");
```

The dummy behaves like a player but is **fully controlled by the server**.

---

# RecordingManager

The `RecordingManager` allows you to **record and replay player movement and actions**.

This can be used for:

- gameplay replays
- scripted events
- demonstrations
- ghost players

Example: starting a recording.

```csharp
var recording = recordingManager.StartRecording(player);
```

Stopping the recording:

```csharp
recordingManager.StopRecording(recording);
```

Playing the recording using a dummy:

```csharp
await recordingManager.PlayRecording(recording);
```

Recordings can also be **stored to disk and loaded later**.

---

# MessageHelper

`MessageHelper` is a small utility class used to **format command responses for player searches**.

It converts a `PlayerSearch` result into a readable `CommandResult`.

Example:

```csharp
var search = playerManager.SearchForPlayers(["Mario"]);

return MessageHelper.FormatMessage(search, "Affected players");
```

The helper automatically handles:

- players that were found
- failed searches
- ambiguous matches

---

# Next Steps

Now that you know the most important managers, you can start combining them with:

- **Commands**
- **Events**
- **Configs**

to create more advanced plugins.