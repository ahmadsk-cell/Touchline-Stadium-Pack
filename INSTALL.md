# Installing the Touchline Stadium Pack

Use Sider with Stadium Server enabled. These paths and keys are for SP Football Life 2027. For Touchline Arena on FL26 or PES 2021, use your own Stadium Server root and overlay bindings. The combined pack, Prologue Pitch, Qist Vault, BootShapes Bridge and ASK Andalus Park were checked on FL27 only.

## Download

Open the [latest release](https://github.com/ahmadsk-cell/Touchline-Stadium-Pack/releases/latest) and choose the pack or an individual stadium under **Assets**. GitHub’s automatic **Source code** archives only contain the guides and previews.

**Upgrading from v1.5.0?** With the game and Sider closed, replace the folders for BootShapes Bridge, ASK Andalus Park, Qist Vault and Prologue Pitch. Keep your existing mappings. Touchline Arena is unchanged. Each ground is standalone. No extra stadium, tournament, Python installation or separate Lua module is needed.

To verify a ZIP, compare its hash with the matching line in `SHA256SUMS.txt` on the same release. Substitute the filename you downloaded.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Touchline-Stadium-Pack-v1.5.1.zip
```

## Add the stadium

1. Close the game and Sider. Back up your map files. If upgrading, move the old folder for each stadium you plan to replace outside the stadiums directory. Keep your existing mappings.
2. Extract your ZIP directly into `SiderAddons\content\stadiums`. Keep each stadium in its own folder. Installing the pack creates this layout.

```text
SiderAddons/
  content/
    stadiums/
      ASK Andalus Park/
        AddOn/
        Asset/
        common/
      BootShapes Bridge/
        AddOn/
        Asset/
        common/
      Prologue Pitch/
        AddOn/
        Asset/
        common/
      Qist Vault/
        AddOn/
        Asset/
        common/
      Touchline Arena/
        AddOn/
        Asset/
        common/
```

3. Choose one mapping method for each new stadium. If a stadium already appears in your search, keep its entry.

## Manual selection in map_teams.txt

For the complete pack, add these five lines to `SiderAddons\content\stadiums\map_teams.txt`. For one ground, add only its line.

```text
-8527, 009, Touchline Arena, Touchline Arena
-8528, 009, ASK Andalus Park, ASK Andalus Park
-8529, 009, BootShapes Bridge, BootShapes Bridge
-8530, 009, Qist Vault, Qist Vault
-8531, 009, Prologue Pitch, Prologue Pitch
```

The first numbers are manual selection placeholders. If already in use, choose different unused negative numbers. Keep **009** for all five venues. The last field selects the stadium folder.

## Competition mapping

For a competition, add the appropriate entry to `SiderAddons\content\stadiums\map_competitions.txt`. The following example selects Touchline Arena for competition 17, ASK Andalus Park for 18, BootShapes Bridge for 19, Qist Vault for 20 and Prologue Pitch for 21. **Replace 17, 18, 19, 20 and 21 with your actual competition IDs.** Check for existing assignments first. Keep all three trailing commas.

```text
17, 009, Touchline Arena, Touchline Arena, , ,
18, 009, ASK Andalus Park, ASK Andalus Park, , ,
19, 009, BootShapes Bridge, BootShapes Bridge, , ,
20, 009, Qist Vault, Qist Vault, , ,
21, 009, Prologue Pitch, Prologue Pitch, , ,
```

Leave Stadium Server on automatic assignments for these mappings to apply. Picking a ground manually overrides automatic selection. The pack makes no changes to teams, competitions, final venues or saves.

If you used the original Touchline Arena search entry below, you can keep it. Use the manual selection lines above for the other stadiums.

```text
0, 009, Touchline Arena, Touchline Arena, , ,
```

## Select the stadium in game

1. Before kickoff, leave the stadium on **Home Ground**. Press **Space** to open Sider.
2. Press **1** until you reach **Stadium Server**, then **0** to reload your maps.
3. If automatic assignments are active, press **9** for manual selection.
4. Press **F3**, type **PROLOGUE**, **QIST**, **BOOTSHAPES**, **ANDALUS** or **TOUCHLINE**, then press **Enter**.
5. Check the name and preview, close Sider’s overlay with **Space** and start the match.

Press **9** again to restore automatic assignments when you finish.

## Watch the opening

Let the pre-match scenes play. Prologue Pitch opens at the timber gate and flies over the roof toward the lake. Qist Vault opens with a continuous flight from the entrance over the roof and into the bowl. BootShapes Bridge opens on the Fit Lab displays before the camera turns toward the pitch. Touchline Arena opens with the plaza, roof and sideline. ASK Andalus Park opens with the fortress, entrance and Royal Pavilion. Try a night fixture for the illuminated exterior. The game determines which scenes play.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| No search result | Save the map, remove any leading `#` on your new line and reload with **0**. Check the commas and folder spelling. |
| Wrong or default stadium | Check that each ground has its own folder directly under `stadiums` with no extra pack or stadium folder in between. Keep ID `009` for all five. |
| Wrong competition venue | Restore automatic assignments with **9** and check existing competition and finals mappings. |
| No opening | Check for both `ent_001_view_` camera files under `common\demo\fixdemo\ent\cut_data`. Other camera mods or competition-specific scenes can override the intro. |
| Dark exterior or incorrect pitch | Keep the whole `AddOn` directory and `addon_config.ini`. Check the seasonal folders under `Clearing\009`, `Vault\009`, `Bridge\009`, `Andalus\009` or `TouchlineGrass\009`. |
| Missing clock on the Halo | The Halo shows scores and crests. Its clock is disabled. |

## Uninstall

Close the game and Sider. Move only the stadium folder you want to remove out of the stadiums directory. Remove its mapping or restore the previous folder and entry.

## Credits

All five grounds are based on assets from the Allianz Field stadium mod. Camera timing and channel layout are adapted from the Santiago Bernabéu stadium mod. See the [license and credits](README.md#license).
