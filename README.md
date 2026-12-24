# Touchline Stadium Pack

**Four fictional stadiums for Sider Stadium Server** · [Download the full pack](https://github.com/ahmadsk-cell/Touchline-Stadium-Pack/releases/latest) · [Install and select a stadium](INSTALL.md) · [All releases](https://github.com/ahmadsk-cell/Touchline-Stadium-Pack/releases)

[![Qist Vault, looking toward the home end and its suspended screen](media/qist.png)](media/qist-opening.mp4)

## Choose your download

Already have v1.3.0? [**Download Qist Vault only**](https://github.com/ahmadsk-cell/Touchline-Stadium-Pack/releases/download/v1.4.0/Qist-Vault-FL27-v0.3.0.zip) and add its mapping below. The other three stadiums are unchanged.

| Stadium | Capacity | Download | Preview |
| --- | ---: | --- | --- |
| [Qist Vault](#qist-vault) | 38,400 | [v0.3.0 · 226 MB](https://github.com/ahmadsk-cell/Touchline-Stadium-Pack/releases/download/v1.4.0/Qist-Vault-FL27-v0.3.0.zip) | [Entrance to pitch](media/qist-opening.mp4) |
| [BootShapes Bridge](#bootshapes-bridge) | 62,000 | [v0.6.0 · 244 MB](https://github.com/ahmadsk-cell/Touchline-Stadium-Pack/releases/download/v1.4.0/BootShapes-Bridge-FL27-v0.6.0.zip) | [Fit Lab opening](media/bridge-opening.mp4) |
| [ASK Andalus Park](#ask-andalus-park) | 55,000 | [v0.5.2 · 275 MB](https://github.com/ahmadsk-cell/Touchline-Stadium-Pack/releases/download/v1.4.0/ASK-Andalus-Park-FL27-v0.5.2.zip) | [Andalus opening](media/andalus-opening.mp4) |
| [Touchline Arena](#touchline-arena) | 85,000 | [v1.1.0 · 251 MB](https://github.com/ahmadsk-cell/Touchline-Stadium-Pack/releases/download/v1.4.0/Touchline-Arena-FL27-v1.1.0.zip) | [Arena opening](media/arena-opening.mp4) |
| **All four stadiums** | | [**Pack v1.4.0 · 1.01 GB**](https://github.com/ahmadsk-cell/Touchline-Stadium-Pack/releases/download/v1.4.0/Touchline-Stadium-Pack-v1.4.0.zip) | [Checksums](https://github.com/ahmadsk-cell/Touchline-Stadium-Pack/releases/download/v1.4.0/SHA256SUMS.txt) |

Each stadium includes its own support files and opening cameras. You need Sider with Stadium Server enabled. No additional stadium or tournament download is required.

## Install

1. Close the game and Sider. Extract your chosen ZIP into `SiderAddons\content\stadiums`. Keep each stadium in its own folder.
2. Add the lines for the grounds you installed to `map_teams.txt` in that directory. Skip any stadium already mapped. Use other unused negative IDs if these are taken.

   ```text
   -8527, 009, Touchline Arena, Touchline Arena
   -8528, 009, ASK Andalus Park, ASK Andalus Park
   -8529, 009, BootShapes Bridge, BootShapes Bridge
   -8530, 009, Qist Vault, Qist Vault
   ```

3. In FL27 before kickoff, press **Space** and cycle with **1** to Stadium Server. Press **0** to reload. If automatic selection is on, press **9**. Press **F3**, type **QIST**, **BOOTSHAPES**, **TOUCHLINE** or **ANDALUS**, then press **Enter**.

All four use stadium ID `009`. Stadium Server selects the folder by name. [Competition mapping](INSTALL.md#competition-mapping) · [Upgrading](INSTALL.md#add-the-stadium) · [Troubleshooting](INSTALL.md#troubleshooting)

## Qist Vault

A single 14-second camera move rises from the entrance, crosses the roof and drops toward The Cage. Both goal stands and the far touchline bring the crowd close to the adboards. On the dark green pitch, 28 alternating stripes fade toward the middle.

| Main entrance | Supporter entrance |
| --- | --- |
| ![Illuminated Qist Vault entrance](media/qist-gate.png) | ![Recessed entrance with a lit lintel, handrails and doors](media/qist-entrance.png) |

The 14 supporter passages have enclosed floors, walls and recessed doors. The stadium uses the game's crowd and requires no custom supporter module.

## BootShapes Bridge

[![BootShapes Bridge with its curved roof and diagonal mowing pattern](media/bridge.png)](media/bridge-opening.mp4)

The 14-second opening starts with boot comparisons in the Fit Lab and pulls back over the stands. A curved roof frames 50 teal-lit suites. Diagonal mowing stripes surround the BootShapes icon at midfield, with navy artificial turf beside the dugouts. Behind the game’s pitchside ads, 58 panels rotate through five brands.

| Fit Lab | Technical area |
| --- | --- |
| ![Boot comparison display in the gallery](media/bridge-fit-lab.png) | ![Covered dugout and navy turf](media/bridge-sideline.png) |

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

The pack was checked with SP Football Life 2027 Stadium Server. BootShapes Bridge v0.6.0 was tested in a live FL27 match. Qist Vault was tested in FL27 before its final entrance revision. The revised passages passed offline visibility checks and still need in-game confirmation. All four grounds passed offline manual and automatic selection checks together across 12 combinations of season, weather and time of day. The latest Andalus exterior lighting still needs live match confirmation. The Royal Pavilion's 60 seats have no spectator assignments. The Touchline Arena Halo clock is disabled.

Touchline Arena also supports Football Life 2026 and PES 2021. Qist Vault, BootShapes Bridge, ASK Andalus Park and the combined pack have not been verified on those versions. Opening scenes depend on the match and installed camera mods. Images and videos are design renders. [Report an issue](https://github.com/ahmadsk-cell/Touchline-Stadium-Pack/issues/new/choose)

## Credits

Stadium design and branding by Touchline. All four venues are based on assets from the Allianz Field stadium mod. Opening camera timing and channel layout are adapted from the Santiago Bernabéu stadium mod. The boards feature Touchline, Prologue, BootShapes, ASK Andalus and Qist. Thanks to the SP Football Life, Sider and Stadium Server communities.

## License

Touchline’s original contributions are licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE). When sharing, include the license text or its official URL and retain the Required Notice in the license file. Third-party assets, camera work, game content and trademarks remain subject to their owners’ terms.
