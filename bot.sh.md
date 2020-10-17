| Command | Action |
| --- | --- |
| `./bot.sh --start` | Start the bot. |
| `./bot.sh --stop` | Stop the bot. |
| `./bot.sh --restart` | Restart the bot. |
| `./bot.sh --update --all` | Update the whole bot.  |
| `./bot.sh --update --files` | Clone the bot  files from this repository. |
| `./bot.sh --update --requirements` | Install requirements via pip. |
| `./bot.sh --update --database` | Update the database. |
| `./bot.sh --dev --testmode` | Creates the file 'testMode'. Once this file is created the script will only be executed in testmode. This prevents for example the download of new files. |
| `./bot.sh --test` | Does nothing. |


| Parameter | Alias |
| --- | --- |
| `--all` | `-a` |
| `--files` | `-f` |
| `--requirements` | `-r` |
| `--database` | `-db` |