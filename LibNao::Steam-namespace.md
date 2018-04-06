This namespace contains various utlity function related to Steam.

- `QString getSteamPath()`

  Reads the Windows registry to get the installation path of Steam. Returns an empty string if no registry entry is found.

- `QStringList getSteamInstallFolders()` 

  Reads the `libraryfolders.vdf` file and returns a list of all Steam install folders.

- `QString getGamePath(QString game, QString def = QString())`

  Tries to find the game folder called `game` in any of the folders returned by `getSteamInstallFolders()`. If found it will return the path, else it'll return `def`, which defaults to an empty string.