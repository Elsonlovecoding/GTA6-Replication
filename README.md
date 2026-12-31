# GTA 6 Replication

**[Play in your browser](https://elsonlovecoding.github.io/GTA6-Replication/)** · **[Watch the 30-second trailer](https://elsonlovecoding.github.io/GTA6-Replication/trailer/)** · [Eco mode](https://elsonlovecoding.github.io/GTA6-Replication/?eco) · [Credits](CREDITS.md)

<a href="https://elsonlovecoding.github.io/GTA6-Replication/trailer/">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="./trailer/still.jpg">
    <img src="./trailer/preview.webp" alt="Watch the 30-second gameplay trailer. Drive across the canal, take the boat out and fly above Heron Cut." width="960">
  </picture>
</a>

Step outside 184 Heron Court, take the sedan across the canal, or board a floatplane for a view of the coast. Heron Cut is a fictional South Florida city with 46 marked destinations and 90 km of roads.

## Your first trip

Use a browser with WebGL 2 and hardware acceleration. Wait for the living room, then click the game or press **W**. To start quietly, press **M** first.

Open the map with **N**, click **Lantern Beach** and choose **Teleport here**. For an aerial view, select **Meridian Sky Garden** on the map or press **P** while on foot to follow the route to the floatplane.

| Action | Controls |
| --- | --- |
| Move, swim and steer | **W A S D** |
| Look around | Move the mouse or drag across the view |
| Run | Hold **Shift**, or tap **X** to toggle Always run |
| Jump or stand | **Space** |
| Sit, open a door or interact | **E** |
| Board or exit a vehicle | **F** |
| Change camera | **C** or **F5** |
| Open the map | **N** |
| Hide or show the minimap | **V** |
| Settings and all controls | **H** |
| Sound and graphics | **M** toggles sound, **Q** switches High and Eco |

On a touchscreen, slide on the left to move and swipe on the right to look around. Tap the on-screen prompts to interact. A standard game controller also works.

## Hosting

This repository contains the playable static build. The `gh-pages` branch serves this build from its root on GitHub Pages. For local play, serve this folder over HTTP, for example with `python3 -m http.server 8000 --bind 127.0.0.1`, then open [the local game](http://127.0.0.1:8000/).

GTA 6 Replication is an independent game set in Heron Cut. It has no affiliation with Rockstar Games or Take-Two Interactive. See the [asset credits](CREDITS.md) and [software notices](notices/) for attribution.
