[![Forest Warden — a castle at sunrise above a forest valley](media/cover.png)](https://forest-warden-project.oakimpala4.chatgpt.site)

# Forest Warden

An offline pixel art tower defense game for Android. Across 25 campaign levels, you build defenses along winding roads, move a hero between lanes and decide where to spend your last few coins before the next wave.

**[Watch the trailer](https://forest-warden-project.oakimpala4.chatgpt.site/#film)** · [MP4 file](media/trailer.mp4) · [Project website](https://forest-warden-project.oakimpala4.chatgpt.site) · [Acquisition listing](https://www.sideprojectors.com/project/116564/forest-warden)

## Holding Citadel Road

Three roads lead to the same castle. A cannon can cover the first bend, but the other two routes join much later. Spending everything near the entrance leaves a gap behind the front line.

[![A Ranger and six tower types defend the bends on Citadel Road](media/defense.webp)](media/citadel.png)

*Close-up of a staged battle running in the game engine. [View the full battlefield](media/citadel.png).*

## From the map to the final wave

| [![Campaign map with a river and ten level markers](media/world.png)](media/world.png) | [![Tower selection and prices at a building site](media/build.png)](media/build.png) |
| --- | --- |
| **Plan the route** · Explore three regions. | **Build a defense** · Choose from six tower types. |
| [![Ranger and towers defending Greenwood in the rain](media/rain.png)](media/rain.png) | [![Druid and defenses at a snowy river crossing](media/blizzard.png)](media/blizzard.png) |
| **Greenwood** · Move the Ranger between bends. | **Storm Gate** · Hold two bridges in a blizzard. |
| [![The Rift King arrives at night and calls runners onto other paths](media/night.png)](media/night.png) | [![Victory screen with star rating, rewards and battle statistics](media/victory.png)](media/victory.png) |
| **Boss encounters** · Watch for reinforcements on other roads. | **After the battle** · Review damage, rewards and hero progress. |

Campaign, Veteran and Endless modes offer different ways to play. The Ranger and Druid have their own abilities and talent choices. Five bosses challenge the player to adapt mid-wave. The Stonewarden, for example, can temporarily disable a tower with a boulder.

## Development notes

- **Android and offline play.** A Java Android app runs the game in a WebView. The JavaScript simulation, HTML5 Canvas renderer, audio and save data all work locally.
- **Rendering.** The simulation advances in fixed 1/60-second steps. The renderer draws terrain, units and effects to an offscreen canvas before presenting the complete frame.
- **Localization and testing.** The interface supports English, Ukrainian, Polish, German, Spanish and French. Automated browser tests check the five boss warning panels in all six languages at eight screen widths, covering 240 layouts.

## About this repository

This public portfolio contains screenshots, a gameplay clip and a trailer. The game source code and Android builds are private. To view the gallery offline, download the repository, extract it and open [index.html](index.html) in a browser.

Trailer music by MintoDog · [Hope](https://opengameart.org/content/hopeorchestral-battle-music)
