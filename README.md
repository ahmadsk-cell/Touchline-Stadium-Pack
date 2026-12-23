# Touchline Stadium Pack

**Two fictional stadiums for Sider Stadium Server** · [Download the full pack](https://github.com/ahmadsk-cell/Touchline-Stadium-Pack/releases/latest) · [Install and select a stadium](INSTALL.md) · [All releases](https://github.com/ahmadsk-cell/Touchline-Stadium-Pack/releases)

| [Touchline Arena](#touchline-arena) · 85,000 seats | [ASK Andalus Park](#ask-andalus-park) · 55,000 seats |
| --- | --- |
| ![Touchline Arena and its suspended Halo](media/arena.png) | ![ASK Andalus Park with the fortress above the roofline](media/andalus.png) |
| [Watch the opening](media/arena-opening.mp4) | [Watch the opening](media/andalus-opening.mp4) |

## Choose your download

[**Touchline Stadium Pack v1.2.0**](https://github.com/ahmadsk-cell/Touchline-Stadium-Pack/releases/tag/v1.2.0) brings both grounds together. Future stadiums and updates will appear on this same [Releases page](https://github.com/ahmadsk-cell/Touchline-Stadium-Pack/releases).

| Download | When to choose it |
| --- | --- |
| [**Full pack** · 532 MB](https://github.com/ahmadsk-cell/Touchline-Stadium-Pack/releases/download/v1.2.0/Touchline-Stadium-Pack-v1.2.0.zip) | Install both stadiums in one extraction. |
| [**ASK Andalus Park v0.5.2** · 275 MB](https://github.com/ahmadsk-cell/Touchline-Stadium-Pack/releases/download/v1.2.0/ASK-Andalus-Park-FL27-v0.5.2.zip) | Add the new stadium if you already have Touchline Arena v1.1.0. |
| [**Touchline Arena v1.1.0** · 251 MB](https://github.com/ahmadsk-cell/Touchline-Stadium-Pack/releases/download/v1.2.0/Touchline-Arena-FL27-v1.1.0.zip) | Install only the original arena. This is the same ZIP as the [previous release](https://github.com/ahmadsk-cell/Touchline-Stadium-Pack/releases/tag/v1.1.0). |

Each stadium runs independently. You need Sider and Stadium Server. Both include their own support files and opening cameras. No additional stadium or tournament download is required.

## Install

1. Close the game and Sider. Extract your chosen ZIP into `SiderAddons\content\stadiums`. Keep each stadium in its own folder.
2. Add the lines for the grounds you installed to `map_teams.txt` in that directory. Skip any stadium already mapped. Use other unused negative IDs if these are taken.

   ```text
   -8527, 009, Touchline Arena, Touchline Arena
   -8528, 009, ASK Andalus Park, ASK Andalus Park
   ```

3. In FL27 before kickoff, press **Space** and cycle with **1** to Stadium Server. Press **0** to reload. If automatic selection is on, press **9**. Press **F3**, type **TOUCHLINE** or **ANDALUS**, then press **Enter**.

Both use stadium ID `009`. Stadium Server selects the folder by name. [Competition mapping](INSTALL.md#competition-mapping) · [Upgrading](INSTALL.md#add-the-stadium) · [Troubleshooting](INSTALL.md#troubleshooting)

## ASK Andalus Park

A hillside fortress overlooks a 55,000-seat bowl. The Royal Pavilion faces the dugouts across an eight-point mowing pattern. The walkout, canopies and entrance carry the same cream and honey stonework. At night, the entrance opens onto a lantern-lit plaza and reflecting pool.

| Royal Pavilion | Night entrance |
| --- | --- |
| ![Royal Pavilion facing the pitch](media/pavilion.png) | ![Stone arches and lanterns at the entrance](media/entrance.png) |

The 14-second opening moves from the skyline to the entrance and into the stands. Behind the game's pitchside ads, 56 panels rotate through five project brands with diagonal wipes. [See the players’ tunnel](media/passage.png)

## Touchline Arena

The 85,000-seat arena has a suspended Halo showing the score and team crests, a glass Skybridge and a Touchline icon mown into midfield. Its four-shot opening takes in the plaza, roof and sideline. [Preview the 219 animated boards](media/led-preview.mp4)

| East stand and Skybridge | Players’ tunnel |
| --- | --- |
| ![The glass Skybridge](media/skybridge.png) | ![The walkout at Touchline Arena](media/tunnel.png) |

## Compatibility and known limitations

The pack was checked with SP Football Life 2027 Stadium Server. Both grounds passed offline manual and automatic selection checks together across 12 combinations of season, weather and time of day. The latest Andalus exterior lighting still needs live match confirmation. The Royal Pavilion's 60 seats have no spectator assignments. The Touchline Arena Halo clock is disabled.

Touchline Arena also supports Football Life 2026 and PES 2021. ASK Andalus Park and the combined pack have not been verified on those versions. Opening scenes depend on the match and installed camera mods. Images and videos are design renders. [Report an issue](https://github.com/ahmadsk-cell/Touchline-Stadium-Pack/issues/new/choose)

## Credits

Stadium design and branding by Touchline. Both venues are based on assets from the Allianz Field stadium mod. Opening camera timing and channel layout are adapted from the Santiago Bernabéu stadium mod. The boards feature Touchline, Prologue, BootShapes, ASK Andalus and Qist. Thanks to the SP Football Life, Sider and Stadium Server communities.

## License

Touchline’s original contributions are licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE). When sharing, include the license text or its official URL and retain the Required Notice in the license file. Third-party assets, camera work, game content and trademarks remain subject to their owners’ terms.
