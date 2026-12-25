# Touchline Stadium Pack

**Five fictional stadiums for Sider Stadium Server** · [Download the full pack](https://github.com/ahmadsk-cell/Touchline-Stadium-Pack/releases/latest) · [Install and select a stadium](INSTALL.md) · [All releases](https://github.com/ahmadsk-cell/Touchline-Stadium-Pack/releases)

[![Prologue Pitch looking over the lake](media/prologue.png)](media/prologue-opening.mp4)

## Choose your download

Guardrails now span the landings above 101 supporter entrances at BootShapes Bridge, ASK Andalus Park and Qist Vault. BootShapes and Andalus also group nearby surfaces together to reduce rendering work during matches. Prologue Pitch has brighter daytime trees, mountains and skies.

**Upgrading from v1.5.0?** With the game and Sider closed, replace the folders for BootShapes Bridge, ASK Andalus Park, Qist Vault and Prologue Pitch. Keep your existing mappings. Touchline Arena is unchanged.

| Stadium | Capacity | Download | Preview |
| --- | ---: | --- | --- |
| [Prologue Pitch](#prologue-pitch) | 12,400 | [v0.1.1 · 289 MB](https://github.com/ahmadsk-cell/Touchline-Stadium-Pack/releases/download/v1.5.1/Prologue-Pitch-FL27-v0.1.1.zip) | [Lakeside opening](media/prologue-opening.mp4) |
| [Qist Vault](#qist-vault) | 38,400 | [v0.3.1 · 227 MB](https://github.com/ahmadsk-cell/Touchline-Stadium-Pack/releases/download/v1.5.1/Qist-Vault-FL27-v0.3.1.zip) | [Entrance to pitch](media/qist-opening.mp4) |
| [BootShapes Bridge](#bootshapes-bridge) | 62,000 | [v0.6.1 · 236 MB](https://github.com/ahmadsk-cell/Touchline-Stadium-Pack/releases/download/v1.5.1/BootShapes-Bridge-FL27-v0.6.1.zip) | [Fit Lab opening](media/bridge-opening.mp4) |
| [ASK Andalus Park](#ask-andalus-park) | 55,000 | [v0.5.3 · 263 MB](https://github.com/ahmadsk-cell/Touchline-Stadium-Pack/releases/download/v1.5.1/ASK-Andalus-Park-FL27-v0.5.3.zip) | [Andalus opening](media/andalus-opening.mp4) |
| [Touchline Arena](#touchline-arena) | 85,000 | [v1.1.0 · 251 MB](https://github.com/ahmadsk-cell/Touchline-Stadium-Pack/releases/download/v1.5.1/Touchline-Arena-FL27-v1.1.0.zip) | [Arena opening](media/arena-opening.mp4) |
| **All five stadiums** | | [**Pack v1.5.1 · 1.31 GB**](https://github.com/ahmadsk-cell/Touchline-Stadium-Pack/releases/download/v1.5.1/Touchline-Stadium-Pack-v1.5.1.zip) | [Checksums](https://github.com/ahmadsk-cell/Touchline-Stadium-Pack/releases/download/v1.5.1/SHA256SUMS.txt) |

Each stadium includes its own support files and opening cameras. You need Sider with Stadium Server enabled. No additional stadium or tournament download is required.

## Stadium IDs

| Stadium folder | FL27 stadium ID | Manual ID in `map_teams.txt` |
| --- | --- | --- |
| Touchline Arena | `009` | `-8527` |
| ASK Andalus Park | `009` | `-8528` |
| BootShapes Bridge | `009` | `-8529` |
| Qist Vault | `009` | `-8530` |
| Prologue Pitch | `009` | `-8531` |

Stadium Server uses the folder name to distinguish venues that share `009`. For [manual selection](INSTALL.md#manual-selection-in-map_teamstxt), use an unused negative ID if one above is taken. For [competition mapping](INSTALL.md#competition-mapping), put the competition ID first, keep `009` second and use the exact stadium folder name.

## Install

1. Close the game and Sider. Extract your chosen ZIP into `SiderAddons\content\stadiums`. Keep each stadium in its own folder.
2. Add the lines for the grounds you installed to `map_teams.txt` in that directory. Skip any stadium already mapped. Use other unused negative IDs if these are taken.

   ```text
   -8527, 009, Touchline Arena, Touchline Arena
   -8528, 009, ASK Andalus Park, ASK Andalus Park
   -8529, 009, BootShapes Bridge, BootShapes Bridge
   -8530, 009, Qist Vault, Qist Vault
   -8531, 009, Prologue Pitch, Prologue Pitch
   ```

3. In FL27 before kickoff, press **Space** and cycle with **1** to Stadium Server. Press **0** to reload. If automatic selection is on, press **9**. Press **F3**, type **PROLOGUE**, **QIST**, **BOOTSHAPES**, **TOUCHLINE** or **ANDALUS**, then press **Enter**.

All five use stadium ID `009`. Stadium Server selects the folder by name. [Competition mapping](INSTALL.md#competition-mapping) · [Upgrading](INSTALL.md#add-the-stadium) · [Troubleshooting](INSTALL.md#troubleshooting)

## Prologue Pitch

Prologue Pitch v0.1.1 brightens the trees and mountain slopes in daytime matches. Clear weather brings blue skies and scattered clouds. Rain and snow use a softer overcast sky. Both night models, the pitch and the intro cameras are unchanged.

Prologue Pitch seats 12,400 on three sides of the field. The open end looks across a lake to pine woods and mountain peaks. The 14-second opening rises over the timber entrance and drops toward the lakeside goal. The Prologue icon is mown into the centre circle.

| Timber canopy and suspended lights | Players’ tunnel |
| --- | --- |
| ![Slatted ceiling, trusses and suspended floodlight rail](media/prologue-roof.png) | ![Timber walkout with dark rubber flooring and a single illuminated Prologue mark](media/prologue-walkout.png) |

The [26 hospitality suites](media/prologue-suites.png) have backlit mountain panels. The tunnel has a textured rubber floor with brass edging. [Watch the opening](media/prologue-opening.mp4).

## Qist Vault

[![Qist Vault, looking toward the home end and its suspended screen](media/qist.png)](media/qist-opening.mp4)

A single 14-second camera move rises from the entrance, crosses the roof and drops toward The Cage. Both goal stands and the far touchline bring the crowd close to the adboards. On the dark green pitch, 28 alternating stripes fade toward the middle.

| Main entrance | Supporter entrance |
| --- | --- |
| ![Illuminated Qist Vault entrance](media/qist-gate.png) | ![Recessed entrance with a lit lintel, handrails and doors](media/qist-entrance.png) |

The 14 supporter passages have enclosed floors, walls, recessed doors and guardrails at the landings. The low front-row rails stay in place. The stadium uses the game's crowd and requires no custom supporter module.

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

All five venues passed offline manual selection and competition mapping checks in FL27 Stadium Server across 12 combinations of season, time and weather. The Prologue Pitch daytime scenery and the optimised BootShapes Bridge and ASK Andalus Park builds were tested in FL27. The guardrails were added afterwards and verified in the exported models. Frame rates will depend on the system and match settings. No FPS benchmark is available.

Prologue Pitch uses baked lake reflections. The Royal Pavilion's 60 seats have no spectator assignments. The Touchline Arena Halo clock is disabled.

Touchline Arena also supports Football Life 2026 and PES 2021. Prologue Pitch, Qist Vault, BootShapes Bridge, ASK Andalus Park and the combined pack have not been verified on those versions. Opening scenes depend on the match and installed camera mods. Images and videos are design renders. [Report an issue](https://github.com/ahmadsk-cell/Touchline-Stadium-Pack/issues/new/choose)

## Credits

Stadium design and branding by Touchline. All five venues are based on assets from the Allianz Field stadium mod. Opening camera timing and channel layout are adapted from the Santiago Bernabéu stadium mod. The boards feature Touchline, Prologue, BootShapes, ASK Andalus and Qist. Thanks to the SP Football Life, Sider and Stadium Server communities.

## License

Touchline’s original contributions are licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE). When sharing, include the license text or its official URL and retain the Required Notice in the license file. Third-party assets, camera work, game content and trademarks remain subject to their owners’ terms.
