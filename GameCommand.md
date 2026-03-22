# Game Command Documentation

This document explains how to use the `game` command to manage and start different game modes on the server.

---

## Overview

The `game` command is the central entry point for controlling game modes. It provides three subcommands:

- `start` — Start a new game mode  
- `end` — End the currently running game  
- `list` — Display available game modes, stage presets, and hint presets  

---

## Ending a Game

```
game end
```

Ends the currently active game session (if one is running).

---

## Listing Available Options

```
game list
```

Displays:
- All available **game modes**
- All **stage presets**
- All **hint presets**

---

## Starting a Game

```
game start (game mode) (stage preset) (hint preset) (players) (additional parameters...)
```

### Example

```
game start hide&seek cap none *
```

Starts a **Hide & Seek** game in **Cap Kingdom** with:
- No hints
- All players participating

---

# Stage Presets

Stage presets define which areas players are allowed to access.

## Default Presets per Kingdom

Each kingdom includes three standard variants:

| Preset        | Description | Example |
|--------------|------------|------------|
| default        | Full kingdom including all subareas | `cap` |
| no-sub  | Only main area, no subareas | `cap-nosub` |
| all    | Start in this kingdom, but all stages are allowed | `cap-all` |

## Behavior

- Players entering **restricted areas** will be automatically moved back to a valid location.
- Example:
  - Hiders cannot enter the **Odyssey**
  - The server will:
    - Teleport players back if needed
    - Automatically place players in correct locations
    - Force seekers into the Odyssey during countdown phases (e.g., in Hide & Seek)

---

# Hint Presets

Hint presets control whether and how player hints are generated.

## Available Presets

| Preset     | Description |
|-----------|------------|
| `none`    | No hints |
| `default` | Uses preset configuration from `gameModes.json` |

## Display Methods

Hints are shown in:
- The **server console**
- In-game UI (requires:
  - **SMOO+**
  - **DSMOOPlus plugin**)

> ⚠️ Web interface support is planned but still **Work in Progress**.

---

## 🔍 Available Hint Types

The server can automatically generate the following hints:

- **Area**  
  e.g. `Overworld`, `SubArea`, `Shiveria`, `DeepWoods`

- **Position**  
  Player coordinates (currently limited usefulness without live map)

- **StageName**  
  Name of the current stage

- **MapNorthSouth**  
  Indicates if player is in the north or south

- **MapEastWest**  
  Indicates if player is in the east or west

- **MapNumber**  
  Numeric grid position

- **MapLetter**  
  Alphabetical grid position

- **MapCell**  
  Full grid coordinate (combination of number + letter)

---

# Player Selection

## Select All Players

```
*
```

Includes every connected player.

---

## Select Specific Players

```
"player1 player2 player3"
```

- Player names must be:
  - **Space-separated**
  - Wrapped in **quotation marks (`"`)**

> ⚠️ Quotes are required, otherwise names will be interpreted as separate arguments.

---

## Exclude Players (Inverted Selection)

```
"!* player1"
```

Includes **all players except `player1`**.

---

# Additional Parameters

Additional parameters can be provided depending on the selected game mode.

---

## Hide & Seek (`hide&seek` / `HideAndSeek`)

```
game start hide&seek (stage preset) (hint preset) (players) (wait time) (seeker amount)
```

### Parameters

| Parameter       | Description |
|----------------|------------|
| `wait time`    | Time in seconds before seekers are released |
| `seeker amount`| Number of players assigned as seekers |

### Example

```
game start hide&seek cap default * 90 2
```

- 2 seekers
- 90 seconds waiting time before seeking begins

---

## Sardines

```
game start sardines (stage preset) (hint preset) (players) (wait time)
```

### Parameters

| Parameter    | Description |
|-------------|------------|
| `wait time` | Time in seconds before players can start searching |

### Example

```
game start sardines cap default * 90
```

- Players must wait **90 seconds** before searching begins

---

# Notes

- Additional parameters **must always come after the player argument**
- Behavior and rules may vary depending on the game mode

---