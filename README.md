# Touchline Arena

**An 85,000-seat stadium for SP Football Life 2027, Football Life 2026 and PES 2021** · v1.1.0

[**Download latest release**](https://github.com/ahmadsk-cell/Touchline-Arena-FL27/releases/latest) · [All versions](https://github.com/ahmadsk-cell/Touchline-Arena-FL27/releases) · [Installation guide](INSTALL.md) · [Report an issue](https://github.com/ahmadsk-cell/Touchline-Arena-FL27/issues/new/choose)

![A wide architectural render of Touchline Arena showing the suspended Halo and three tiers of seating](media/arena.png)

Touchline Arena is a fictional ground built for big nights and everyday kickoffs. Gold lighting runs through the roof trusses, a glass Skybridge spans the east stand, and the Touchline icon is mown into the grass at midfield.

**Standalone for FL27, FL26 and PES 2021.** You need SP Football Life 2027, Football Life 2026 or PES 2021, with Sider and Stadium Server enabled. No other stadium download is required.

## New in v1.1.0

[Watch the 12-second opening preview](media/arena-opening.mp4) · [Download the stadium ZIP](https://github.com/ahmadsk-cell/Touchline-Arena-FL27/releases/download/v1.1.0/Touchline-Arena-FL27-v1.1.0.zip)

The pre-match camera starts above the stadium, cuts to the south entrance, descends over the roof and finishes at the sideline. A landscaped plaza, parkway and surrounding buildings frame the approach. At night, the canopy, façade and entrance light up.

The opening runs in the game when it calls the supported pre-match sequence. The linked video is a design render. Crowd, weather and lighting vary in play. The ZIP includes both exterior models and the camera files. No extra Lua module or tournament installation is required.

**Upgrading from v1.0.0?** Keep your existing maps and replace the entire stadium folder with the [new version](INSTALL.md#add-the-stadium).

## Inside the arena

- **The Halo** carries eight screens facing the pitch and the stands. It uses the game’s score and team crest displays.
- **The pitch** has separate day and night grass, concentric mowing rings, a matte surround and darker green coaching areas.
- **The stands** feature 219 custom LED boards with staggered diagonal wipes. The game supplies the pitchside advertising.
- **The walkout** leads through a dark glass tunnel to the dugouts beneath the gold-lit roof.

| East stand and Skybridge | Players’ tunnel |
| --- | --- |
| ![Skybridge above the east stand](media/skybridge.png) | ![Glass walkout tunnel](media/tunnel.png) |

*Architectural renders. Lighting and screen content can vary in game.* [Watch the LED rotation preview](media/led-preview.mp4)

## Install

1. Open the [latest release](https://github.com/ahmadsk-cell/Touchline-Arena-FL27/releases/latest) and download the versioned stadium ZIP under **Assets**, for example `Touchline-Arena-FL27-v1.1.0.zip`. GitHub’s automatic source archives contain the documentation and previews.
2. Extract the ZIP into `SiderAddons\content\stadiums`. The ZIP already includes the `Touchline Arena` folder.
3. Add the [competition mapping](INSTALL.md#competition-mapping) below to `SiderAddons\content\stadiums\map_competitions.txt` for manual selection in FL27. Keep the trailing commas. Skip this step if you already added Touchline Arena to `map_teams.txt`.

   ```text
   0, 009, Touchline Arena, Touchline Arena, , ,
   ```

### Select Touchline Arena in FL27

Before kickoff, press **Spacebar** to open Sider and **1** until you reach Stadium Server. Press **0** to reload the maps. If automatic assignments are active, press **9** for manual selection. Press **F3**, type `Touchline` and press **Enter**.

[Step-by-step selection guide](INSTALL.md#select-the-stadium-in-game) · [Troubleshooting](INSTALL.md#troubleshooting)

## Compatibility and known limitations

The Halo displays the match score and club crests. The score has been confirmed in play. The Halo clock remains disabled.

The v1.1.0 ZIP passed isolated checks with FL27 Stadium Server for manual and automatic selection across 12 combinations of season, weather and lighting each. The opening assets have been seen in FL27. The standalone ZIP has not had a separate live match test. FL26 and PES 2021 players should check that their Stadium Server supports weather-specific AddOn folders and opening cameras. These new features were checked on FL27 only.

## Credits

Based on assets from the Allianz Field stadium mod. The new opening uses custom Touchline camera movements with timing and channel layout adapted from the Santiago Bernabéu stadium mod.

Stadium design and branding by Touchline. The arena features Prologue, BootShapes, ASK Andalus and Qist. Thanks to the SP Football Life, Sider and Stadium Server teams for the tools that make stadium mods possible.

Touchline Arena is an independent community project. This repository hosts downloads, guides and issue reports.

## License

Touchline’s original contributions to this stadium are licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE). You may use, modify and share them for noncommercial purposes under those terms. When sharing, include the license text or its official URL and retain the Required Notice in the license file.

Third-party stadium assets, camera work, game content and trademarks remain subject to their owners’ terms.
