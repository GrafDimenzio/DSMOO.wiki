# Creating a DSMOO Plugin

## Notice
If you want to jump straight into development without reading the full guide, you can use these projects as reference implementations:

- [DSMOODiscordBot](https://github.com/GrafDimenzio/DSMOO/tree/master/DSMOODiscordBot)
- [DSMOOFlip](https://github.com/GrafDimenzio/DSMOO/tree/master/DSMOOFlip)

They provide simple examples of how a DSMOO plugin is structured.

---

# Requirements

Before creating a plugin, make sure you have:

- **.NET 8.0 SDK**
- A **C# IDE** (Visual Studio, Rider, VS Code, etc.)
- Basic knowledge of **C# and NuGet packages**

---

# Setting Up the Project

1. Create a new **C# project targeting .NET 8.0** (the version currently used by DSMOO).
2. Install the **NuGet package `DSMOO.Server`**.

This package depends on **DSMOO.Framework**, which will automatically be installed as well.

If you are unsure how to install NuGet packages, refer to the documentation of your IDE.

---

## Optional Packages

You may also notice the following additional packages:

### DSMOO.Plus

Install **DSMOO.Plus** if your plugin requires **SMOO+ exclusive features**.

> ⚠ **Warning**  
> If your plugin depends on DSMOO.Plus, clearly state this in your README so users know that **DSMOOPlus must be installed** for the plugin to work.

---

### DSMOO.WebInterface

Install **DSMOO.WebInterface** if you want to **add custom pages to the DSMOO web interface**.

---

# Entry Point

To start executing code, you must create a class that inherits from:

`DSMOOFramework.Managers.Manager`

The framework automatically scans for classes that inherit from `Manager` and creates an instance of them.

Your entry point is the **Initialize() method**, which is called once when the plugin is loaded.

Example:

```csharp
using DSMOOFramework.Managers;

public class ExampleManager: Manager
{
    public override void Initialize()
    {

    }
}
```

At this stage the plugin does nothing yet, but the structure is correct.

---

# Dependency Injection

DSMOO uses **dependency injection**.  
This means the framework automatically provides objects that you request in your constructor.

Commonly used objects include:

- `ILogger`
- `EventManager`

Example:

```csharp
using DSMOOFramework.Logger;
using DSMOOFramework.Managers;
using DSMOOServer.API.Events;

public class ExampleManager: Manager
{
    private readonly ILogger _logger;
    private readonly EventManager _eventManager;

    public ExampleManager(ILogger logger, EventManager eventManager)
    {
        _logger = logger;
        _eventManager = eventManager;
    }

    public override void Initialize()
    {
        _logger.Info("Loaded ExampleManager");
    }
}
```

---

## Primary Constructor (Modern C#)

Newer C# versions allow a shorter syntax using **primary constructors**:

```csharp
using DSMOOFramework.Logger;
using DSMOOFramework.Managers;
using DSMOOServer.API.Events;

public class ExampleManager(ILogger logger, EventManager eventManager) : Manager
{
    public override void Initialize()
    {
        logger.Info("Loaded ExampleManager");
    }
}
```

---

# Using Events

Most plugins react to **events happening on the server**.

The `EventManager` contains many events you can subscribe to.

Example: Logging when a player joins the server.

```csharp
using DSMOOFramework.Logger;
using DSMOOFramework.Managers;
using DSMOOServer.API.Events;
using DSMOOServer.API.Events.Args;

public class ExampleManager(ILogger logger, EventManager eventManager) : Manager
{
    public override void Initialize()
    {
        logger.Info("Loaded ExampleManager");
        eventManager.OnPlayerJoined.Subscribe(OnPlayerJoined);
    }

    private void OnPlayerJoined(PlayerJoinedEventArgs eventArgs)
    {
        logger.Warn($"Player {eventArgs.Player.Name} joined the Server!!!");
    }
}
```

Now your plugin reacts whenever a player joins the server.

---

# Registering the Plugin

At this point the plugin runs, but the **server still does not know it is a plugin**.  
Because of that it will not appear in the `plugin` command.

To register it, you must add the **`Plugin` attribute** to any class in your project.

Example:

```csharp
using DSMOOFramework.Logger;
using DSMOOFramework.Managers;
using DSMOOFramework.Plugins;
using DSMOOServer.API.Events;
using DSMOOServer.API.Events.Args;

[Plugin(
    Name = "ExamplePlugin",
    Author = "Dimenzio",
    Description = "Small Example Plugin",
    Version = "1.0.0",
    Repository = "None"
)]
public class ExampleManager(ILogger logger, EventManager eventManager) : Manager
{
    public override void Initialize()
    {
        logger.Info("Loaded ExampleManager");
        eventManager.OnPlayerJoined.Subscribe(OnPlayerJoined);
    }

    private void OnPlayerJoined(PlayerJoinedEventArgs eventArgs)
    {
        logger.Warn($"Player {eventArgs.Player.Name} joined the Server!!!");
    }
}
```

Now the server recognizes your project as a plugin and it will appear in the **plugin command list**.

---

# Next Steps

Your plugin is now functional.

The next recommended step is creating a configuration file for your plugin:

➡ https://github.com/GrafDimenzio/DSMOO/wiki/Config

This allows users to easily customize the behavior of your plugin.