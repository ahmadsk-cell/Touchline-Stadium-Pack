# Installing Touchline Arena

Use SP Football Life 2027 with Sider and Stadium Server enabled. You do not need Allianz Field, Python or a separate installer.

## Download

Open [Releases](https://github.com/ahmadsk-cell/Touchline-Arena-FL27/releases) and choose a version. Under **Assets**, download **Touchline-Arena-FL27-v1.0.0.zip** for version 1.0.0. GitHub’s source archives contain the guides and previews only.

To verify the download, compare the result of this PowerShell command with the matching `.sha256` file. For another version, substitute its ZIP filename.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Touchline-Arena-FL27-v1.0.0.zip
```

## Add the stadium

1. Close FL27 and Sider. Back up `SiderAddons\content\stadiums\map_teams.txt` and move any previous Touchline Arena folder somewhere safe outside the stadiums directory.
2. Extract the ZIP directly into `SiderAddons\content\stadiums`. Check that the folder looks like this.

   ```text
   stadiums/
   ├── map_teams.txt
   └── Touchline Arena/
       ├── AddOn/
       ├── Asset/
       └── common/
   ```

3. If Touchline Arena is already listed in `map_teams.txt`, keep that entry. Otherwise, append the following line once. If another entry already uses `-8527`, choose an unused negative placeholder ID. Keep the stadium ID `009`.

   ```text
   -8527, 009, Touchline Arena, Touchline Arena
   ```

4. Start FL27 with Sider. Open Stadium Server, switch to manual selection, search for **Touchline Arena**, and start a new match.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| No stadium in search | Confirm the mapping was saved and the folder name is exactly `Touchline Arena`. Restart Sider. |
| Default ground appears | Check for a nested `Touchline Arena\Touchline Arena` folder and confirm the stadium ID is `009`. |
| Daytime grass looks wrong | Check that the ZIP’s `AddOn` folder is present. |
| Score or crest looks wrong | Capture a screenshot and report the competition, teams, match time and camera. The Halo clock is disabled. |

## Uninstall

With FL27 and Sider closed, move the Touchline Arena folder out of the stadiums directory. Remove only the mapping you added. If you upgraded from an earlier version, restore the previous folder and its mapping.

## Credits

Based on assets from the Allianz Field stadium mod.
