# Spidertron Logistic Network

A Factorio mod that builds a spidertron-based logistic network. Targets **Factorio 2.1** (`factorio_version` = `"2.1"`).

## Project layout

```
info.json          Mod metadata (name, version, factorio_version, dependencies)
data.lua           Prototype definitions (data stage)
control.lua        Runtime script (control stage)
locale/en/         Translatable strings
changelog.txt      Version history (Factorio format)
```

Files follow the official modding structure: https://lua-api.factorio.com/latest/auxiliary/mod-structure.html

## Development

Factorio loads mods from its `mods` folder. Either copy this folder there, or link it:

```powershell
New-Item -ItemType SymbolicLink -Path "$env:APPDATA\Factorio\mods\spidertron-logistic-network" -Target "C:\Users\admin\IdeaProjects\Spidertron-Logistic-Network"
```

Start Factorio 2.1, enable the mod, and check the log for `Spidertron Logistic Network: initialised`.

## Release

Package as a zip named `spidertron-logistic-network_<version>.zip` with a single top-level folder `spidertron-logistic-network_<version>/`, then upload to the Factorio mod portal.

## License

MIT, see [LICENSE](LICENSE).
