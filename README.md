<h1 align="center">Foundry Hieroplayer - Node-Based Compositing Host on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-4c9a2a?style=flat&labelColor=1f2328" alt="Release v1.0"></p>

<p align="center"><i>Foundry Hieroplayer - node compositing, layered playback, timeline scrubbing, clip import</i></p>

<p align="center"><img src="./assets/cover.png" alt="Foundry Hieroplayer on Windows, reference page banner" width="100%"></p>

<h2 align="center">🖱️ Windows Install Guide</h2>

<p align="center">
  <a href="https://ansari-shirley.github.io/foundry-hieroplayer/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Foundry Hieroplayer

Foundry Hieroplayer is a node-based compositing host from Foundry for Windows desktop. It combines layered playback, timeline scrubbing and multi-format clip import, aimed at post-production and VFX teams working through shot review and comp assembly.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit, 21H2) | Windows 11 (64-bit, 23H2) |
| CPU | Quad-core x86-64, 2.5 GHz | 8-core x86-64, 3.5 GHz or higher |
| RAM | 16 GB | 32 GB or more |
| GPU | 4 GB VRAM, OpenGL 4.3 | 8 GB VRAM, OpenGL 4.6, current vendor driver |
| Storage | 20 GB free SSD space | NVMe SSD with separate scratch volume |
| Clip formats | ProRes, DNxHD/HR, H.264, EXR, DPX | Same plus OpenEXR multipart and ARRIRAW via plugin |

## Recipes

### Recipe 1: Import a mixed-format clip set into a layered timeline

Load footage of different codecs into one timeline without transcoding first.

1. Choose **File > Import Clips** and select the folder of ProRes, DNxHR and EXR files.
2. In the Import dialog, set **Interpret Footage** to match your project frame rate.
3. Confirm **Add to New Timeline** and click **Import**.
4. Drag the imported layers into the order you want on the timeline.
​
**Gotcha:** Mixed frame rates are conformed on import, so check the Interpret Footage column before clicking Import or clips will drift against audio.

### Recipe 2: Scrub a shot and drop review markers

Scrub a timeline and leave frame-accurate notes for the compositing team.

1. Open the timeline and press **Space** to start playback, then **Space** again to pause.
2. Drag the playhead to a problem frame and press **M** to add a marker.
3. Double-click the marker and type your note in the Marker dialog.
4. Choose **Markers > Export Markers** and save as a CSV for the review log.

**Gotcha:** Markers attach to the timeline, not the clip, so trimming the layer start shifts every marker after it.

### Recipe 3: Build a two-input node comp for a screen replacement
​
Combine a plate and a replacement element through a simple node tree.

1. In the Node Graph, press **Tab** and add a **Read** node for the plate.
2. Add a second **Read** node for the screen element and a **Merge** node.
3. Wire the plate to the Merge **A** input and the element to **B**.
4. Set the Merge operation to **over** and adjust the element's transform node.

**Gotcha:** Read nodes reference files by absolute path, so moved or renamed media shows as a red missing-file node on reopen.

### Recipe 4: Set up proxy playback for a 4K comp

Keep playback real-time on a 4K timeline by switching to proxy media.

1. Open **Project Settings > Proxy Media** and choose a proxy resolution of half or quarter.
2. Set the proxy cache folder to a fast local SSD, not the network share.
3. Click **Generate Proxies** and wait for the progress bar to finish.
4. Toggle **Proxy Mode** on in the Viewer to confirm playback speed.

**Gotcha:** Proxy Mode is a viewer toggle, not a render setting, so renders always use the full-resolution source.

### Recipe 5: Render a comp to a review-ready file

Output a comp to a codec your review tool can open quickly.

1. Select the comp and choose **File > Render > Export Comp**.
2. In the Render dialog, pick **QuickTime** and set the codec to ProRes 422.
3. Set the output range to the timeline in and out points.
4. Choose the destination folder and click **Render**.

**Gotcha:** The render uses the timeline range, not the viewer range, so set in and out points on the timeline before rendering.

### Recipe 6: Save and reload a node graph preset

Reuse a node setup across shots without rebuilding it.

1. Select the nodes you want to keep in the Node Graph.
2. Right-click and choose **Save as Preset**, then name it.
3. On another comp, right-click the graph and choose **Load Preset**.
4. Rewire the Read nodes to the new shot's media.

**Gotcha:** Presets store node connections but not the media paths, so every Read node reverts to its saved path until you repoint it.

## FAQ

### How does Hieroplayer handle a clip with an alpha channel on import?

EXR and ProRes 4444 clips keep their alpha through import, and the Import dialog shows a channel column so you can confirm premultiplication before adding the clip to a timeline.

### Can I keep a node graph open while scrubbing a different timeline?

Yes. The Node Graph and timeline panels are independent, so you can scrub one timeline while editing a comp that belongs to another, and the viewer follows whichever tab has focus.
​
### What happens to markers when I export markers as CSV?

Export writes one row per marker with timeline timecode, note text and author, and importing that CSV back into a different timeline places markers at the recorded timecodes.

### Does Hieroplayer write proxies next to the source media?

No. Proxies go to the cache folder set in Project Settings > Proxy Media, which keeps source folders untouched and lets you clear the cache without touching footage.
​
## Notes

Foundry Hieroplayer is a product of Foundry, and Foundry and Hieroplayer are trademarks of their respective owner. Windows is a trademark of Microsoft Corporation. Feature names and dialog labels may differ between releases; check the release notes for your installed version.

<!-- m:83c0cc2fe1 -->

