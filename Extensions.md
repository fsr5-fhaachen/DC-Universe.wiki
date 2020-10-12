Extensions provide all functions of the bot that can be used in Discord. Even loading and deactivating extensions is controlled by an extension (which is a special case).

# Load, disable and reload extensions
The following commands are available for this:

| Command | Argument(s) | Description| Example |
|---|---|---|---|
| `!load` | `extension: str` | loads an extension | `!load general` |
| `!unload` | `extension: str` | unloads an extension | `!unload general` |
| `!reload` | `extension: str` | reloads an extension | `!reload general` |

By the way, you can display all loaded and unloaded extensions with '!extensions'. Prerequisite for the listing is that it has been loaded at least once with the `!load` command (only the extension management extension is an exception here again).

# Create a new extension
The name of each extension must be lower case and contain only letters.

## Meta file
Each extension should have a meta file. Meta information is stored in this file. The meta file for a new extension is placed in the directory `/extensions/meta/` and is named after the name of the extension. The file extension is `.json`.

An example for the extension `general` is `general.json`:
```JSON
{
    "name": "general",
    "description": "Bietet grundlegende Befehle wie den Befehl `!info` und `!hilfe`.",
    "author": "Titus Kirch"
}
```

## Extension file