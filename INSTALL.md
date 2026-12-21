# Installing Touchline Arena

Enable Sider and Stadium Server before selecting the stadium. The paths and keys below are for FL27. You do not need Allianz Field, Python or a separate installer.

## Download

Open [Releases](https://github.com/ahmadsk-cell/Touchline-Arena-FL27/releases) and choose a version. Under **Assets**, download **Touchline-Arena-FL27-v1.0.0.zip** for version 1.0.0. GitHub’s source archives contain the guides and previews only.

To verify the download, compare the result of this PowerShell command with the matching `.sha256` file. For another version, substitute its ZIP filename.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Touchline-Arena-FL27-v1.0.0.zip
```

## Add the stadium

1. Close the game and Sider. Open `SiderAddons\content\stadiums` and back up the mapping file you plan to edit. Move any previous Touchline Arena folder outside the stadiums directory.
2. Extract the ZIP directly into `SiderAddons\content\stadiums`. The ZIP already contains the `Touchline Arena` folder.

   ```text
   stadiums/
   ├── map_competitions.txt
   ├── map_teams.txt
   └── Touchline Arena/
       ├── AddOn/
       ├── Asset/
       └── common/
   ```

## Competition mapping

**Already added Touchline Arena to `map_teams.txt`?** Keep that entry and skip to [Select the stadium in game](#select-the-stadium-in-game). You only need one mapping for manual selection.

For manual selection in FL27, add this line once to `SiderAddons\content\stadiums\map_competitions.txt` and save the file.

```text
0, 009, Touchline Arena, Touchline Arena, , ,
```

Keep all three trailing commas. They leave the final three fields empty. The stadium ID is **`009`**. The first `Touchline Arena` is the display name and the second is the folder name.

To assign the stadium to a specific competition, replace the first `0` with that competition’s ID. Keep `009` in the second field. Use **automatic map assignments** for competition mappings. Manual selection overrides them.

### Alternative mapping in map_teams.txt

If you prefer to use `map_teams.txt` for manual selection, add this line there instead. If `-8527` is already taken, choose an unused negative placeholder ID.

```text
-8527, 009, Touchline Arena, Touchline Arena
```

## Select the stadium in game

Start the game with Sider and follow these steps before kickoff. These are the FL27 keys. If your setup uses different bindings, follow the prompts in the overlay.

1. Press **Spacebar** to open the Sider overlay.
2. Press **1** until you see **Stadium Server**.
3. Press **0** to reload the mapping files.
4. If the overlay shows automatic map assignments, press **9** to switch to **manual selection**.
5. Press **F3**, type `Touchline` and press **Enter**.
6. Confirm that the overlay shows **Touchline Arena**, close it with **Spacebar** and start the match.

To return to automatic map assignments, press **9** again in Stadium Server.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| No stadium in search | Check that the line has no leading `#`. In `map_competitions.txt`, keep the trailing commas. Save and press **0** in Stadium Server, then repeat the search. |
| Default ground appears | Check for a nested `Touchline Arena\Touchline Arena` folder and confirm the stadium ID is `009`. |
| Daytime grass looks wrong | Check that the ZIP’s `AddOn` folder is present. |
| Score or crest looks wrong | Capture a screenshot and report the competition, teams, match time and camera. The Halo clock is disabled. |

## Uninstall

With the game and Sider closed, move the Touchline Arena folder out of the stadiums directory. Remove only the mapping you added. If you upgraded from an earlier version, restore the previous folder and its mapping.

## Credits

Based on assets from the Allianz Field stadium mod.
