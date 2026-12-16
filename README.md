# Blue Angel M9 for the Baofeng DM-32UV

Blue Angel combines multimode DM-32UV firmware with Mini TEXT for the UV-5R Mini running N40, an offline GPS map, and a customizable display. Mini_Media is the companion desktop browser editor for channels, zones, menus, maps, startup images, and sounds.

**Hardware target:** Baofeng DM-32UV. **Release:** M9, build `9869ba4d-Mini9`. The UV-5R Mini uses its own firmware.

[Installation](#installation-and-recovery) · [Radio programming](#program-channels-zones-and-settings) · [Map setup](#build-and-program-a-map) · [Mini TEXT](#exchange-a-text-with-the-mini) · [Troubleshooting](#troubleshooting) · [Building from source](#building-from-source)

## Files you need

| File | Use |
| --- | --- |
| [M9 firmware](firmware/DM32UV-Blue-Angel-M9.bin) | Load this application into the DM-32UV web flasher. |
| [Mini_Media.html](Mini_Media.html) | Download the HTML file and open it locally in desktop Chrome or Edge. GitHub displays the source when you browse the file. |
| [M9 source archive](DM32UV-Blue-Angel-M9-source.tar.gz) | Prepared firmware tree, editor sources, tests, and build instructions. |
| [Release checksums](firmware/SHA256SUMS.txt) | Verify the downloaded binary and companion files. |

The firmware image and a saved codeplug both use the `.bin` extension. The web flasher installs the firmware image. Mini_Media opens and writes the codeplug, which holds your programmed channels and settings.

## Features and compatibility

| Feature | What M9 provides |
| --- | --- |
| Digital voice | D-STAR DV simplex, M17 with Codec 2, YSF C4FM V/D-1, DN and VW, conventional NXDN48 and NXDN96, P25 Phase 1 conventional and trunked operation, and DMR voice, contacts and talkgroups. D-STAR and M17 are experimental upstream. YSF voice and P25 trunking still need on-air checks on this build. |
| Analog | FM voice, CTCSS/DCS, channel and VFO scanning, broadcast FM, and receive-only AM including aviation. |
| DM-32UV controls | The DM-32UV menus, programmable keys, GPS/APRS and radio programming interface come from the multimode project. Factory key assignments and saved codeplugs can differ. |
| Programmable storage | Up to 1,024 channels, 68 zones and 1,024 editable contacts. The callsign lookup database is separate. Baofeng advertises 4,000 channels, 250 zones and 50,000 digital contacts for factory firmware. |
| Other factory functions | M9 has no established equivalent for the ten-hour recorder, fall alarm or automatic NOAA weather alert. DMR replay handles recent audio. Factory feature parity is incomplete. |
| Mini differences | Mini TEXT keeps 12 recent entries, compared with 256 on N40. Text transmissions use the DM-32UV's lowest calibrated power. The fresh display setting dims after 5 seconds and turns off after 10. The DM-32UV uses its own keypad layout, battery display and channel editor. |

Use the factory firmware if you need the recorder, fall alarm, weather alerts or full factory codeplug capacity. The upstream project keeps D-STAR in this configuration with the embedded HTTP service and single-frequency repeater switched off. [Factory specifications](https://www.baofengradio.com/products/dm-32uv) · [Multimode firmware and current RF test notes](https://github.com/donttellmeimcute/DM32-nxdn-p25/tree/9869ba4dbf5add101c35e22b0d339fbf16e04f46)

## Installation and recovery

1. Save the factory codeplug and a full backup for this specific radio. Keep the backup and the original firmware on your computer. Check the radio model and hardware revision against the flasher's identification.
2. Open the flasher in desktop Chrome or Edge, select **Baofeng DM-32UV**, and choose **Use my own firmware build**. Select `DM32UV-Blue-Angel-M9.bin` from the extracted package. Use the file's SHA-256 in `SHA256SUMS.txt` to verify the original download. [DM-32UV web flasher](https://donttellmeimcute.github.io/dm32-web-cps-flasher/en/flash/index.html)
3. Follow the flasher's backup and codec steps. The package contains a codec-free application. Keep the DM-32UV's own AMBE codec or let the flasher extract the matching codec from your factory file. Digital modes that use AMBE need that step for voice.
4. On first boot, check the build ID **9869ba4d-Mini9** in the radio information. To activate the theme on an existing setup, choose **Blue Angel** under **Settings → Display → Visual style**, with the dark theme and default accent. A previously installed custom startup picture takes priority.
5. Program DM-32UV channels, zones, contacts and talkgroups in Mini_Media under **Radio programming**. For recovery, use the flasher's restore option with this radio's saved backup. [DM-32UV codeplug editor](https://donttellmeimcute.github.io/dm32-web-cps-flasher/en/codeplug/)
  
To check your firmware download on Windows, run the following command from the extracted release folder and compare its output with SHA256SUMS.txt.

```powershell
Get-FileHash .\DM32UV-Blue-Angel-M9.bin -Algorithm SHA256
```

After installation, close the flasher so Mini_Media can use the programming port. Read the radio and save its codeplug before making your first edits.

## Program channels, zones and Settings

1. Extract the release ZIP and open **Mini_Media.html** in desktop Chrome or Edge. In **Radio programming**, choose **Read from Radio** to start from this radio, or **Open File** to load a saved codeplug. Use **Save** to keep a backup.
2. In **Channels**, choose **Add** or edit an existing channel. Double-click a cell to change its name or frequencies. Use the row's edit button for its full analog or digital settings.
3. In **Zones**, add or rename a zone. Open its membership editor, add channels, and use **Move up** or **Move down** to arrange how they appear on the radio. Save the membership dialog.
4. In **Settings menu**, select a category and move it up or down. To regroup a setting, select it, choose its destination, and click **Move setting**. You can also reorder settings within a category. **Undo**, **Redo** and **Restore default layout** are available. The radio applies its normal hardware and feature visibility rules.
5. Choose **Save → Codeplug File (.bin)** to keep an edited file, or **Write to Radio** to apply it. With M2 or later installed, open **Settings** on the radio to see the new order. Channels and zones can also be programmed while running M1. Custom Settings order requires M2 or later. Mini TEXT placement inside Messages requires M3 or later. Moving Tools actions onto the main menu requires M4.

## Scroll through channels in a zone

On the Home screen, **Down** selects the next channel in the zone’s programmed order. **Up** selects the previous channel. From channel 1, Up wraps to the last channel and Down selects channel 2. This also applies to a channel pane in dual watch. The channel knob, VFO tuning, menu navigation and the separate zone or talk-target assignments keep their existing behavior.

## Move a Tools action to the main menu

1. Install the included M9 firmware on the DM-32UV and open **Mini_Media.html** in desktop Chrome or Edge. Under **Radio programming**, choose **Read from Radio**, or choose **Open File** for an existing codeplug.
2. Open **Settings menu**. Under **Main menu**, select **Mini TEXT** or another action in **Inside Tools** and click **Move to main menu**. If Mini TEXT currently appears only inside Messages, use **Show Mini TEXT in → Main menu**.
3. Select an action in **On the main menu** and use **Move up** or **Move down** to order the moved actions. **Move back to Tools** returns it to Tools. **Undo** and **Redo** also work.
4. Choose **Write to Radio** to apply the layout, or **Save → Codeplug File (.bin)** to keep a copy. On the radio, open the main menu and scroll past **Settings**. The first three moved actions also open with **8**, **9** and **0**.

Existing codeplugs keep their M3 choices until edited. Moving Mini TEXT with the move button gives it one location. Choose **Main menu and Messages** if you also want a shortcut inside the inbox.

## Exchange a text with the Mini

1. Select the same analog FM simplex frequency on both radios. Turn off scanning, dual watch and repeater offset. Use a frequency on which both radios may transmit. For the first check, use a plain channel with no tone squelch.
2. Open **Mini TEXT** from your selected menu on the DM-32UV and **Menu → TEXT** on the N40 Mini. Leave both apps open. On the DM-32UV, select **Write message** or a preset. Hold **OK** on a preset to edit it.
3. Send a short message and wait for **Delivered**. That status requires a matching reply from the receiving radio. Send a reply from the Mini, then try a message longer than 25 characters to check both fragments. The maximum is 50 characters.
4. Back out of the text app to resume voice operation. Use the DM-32UV's normal **Messages** menu for DMR messaging.

**Search** opens the DM-32UV's Monitor Scan. **ScanQT** reads a tone on the tuned analog frequency. **Fox Hunt** displays current and peak signal strength. Select the distance to a known transmitter, then **Set reference**. The estimated range depends on antenna orientation, terrain and reflections.

## Choose day, night, or mode colors

On the radio, go to **Settings → Display → Theme**. Day uses black text on white. Night monochrome uses white text on black. The original color themes are available in the same list.

In **Mini_Media → Radio programming → Display**, choose the display mode. In color mode, set the Home accent for FM, DMR, P25, NXDN, YSF, M17, or D-STAR. Use **Preview mode** to inspect each color. The radio uses the nearest RGB565 color and keeps channel text legible against its background. **Write to Radio** applies the settings. Power-cycle to load a newly programmed theme.

## Build and program a map

1. Install M9 and open the matching **Mini_Media.html** in desktop Chrome or Edge. Choose **Radio programming → Read from Radio** and save a backup. Open **Maps** and select **Overview**.
2. Enter one **latitude, longitude** pair for each corner in decimal degrees. Use negative numbers for south and west. You can paste a pair into a row, paste all four rows, or choose **Import corners** for a CSV or text file. **Example CSV** downloads a working example. **Save corners** saves your own selection.
3. Choose **Download & build map**. Mini_Media requests road data and terrain elevations, calculates contours at 10-metre intervals, and clips the lines to the four sides. You can change the interval under **Layers and contour spacing**. Flat areas may need a smaller interval.
4. Inspect the preview for roads and brown contour lines. Pan by dragging, zoom with the buttons, or choose **Fit map**. Shift-drag to select a new rectangle, then rebuild. Editing the form leaves the previous map in place until a build succeeds.
5. Choose **Write to radio** and wait for verification to finish. On the radio, open **Tools → Map**. Once written, the map works without an internet connection.

### Corner file example

This example covers a small part of Wilmington, Delaware. Unlabelled pairs must be in NW, NE, SW, SE order. Labelled rows may be in any order. The corners can form a tilted area. Keep the top corners north of their matching bottom corners, and the left corners west of the right ones. Split areas crossing the international date line.

```csv
corner,latitude,longitude
NW,39.744,-75.552
NE,39.744,-75.542
SW,39.737,-75.552
SE,39.737,-75.542
```

### File uploads and offline maps

Open **Map files · optional uploads** after entering the corners. Each supplied file replaces the corresponding download. To work completely offline, select both sources or turn off layers you do not need. Then choose **Build with selected files**.

| Layer | File and source |
| --- | --- |
| Roads and trails | Download the smallest regional **.osm.pbf** covering the area from [Geofabrik](https://download.geofabrik.de/). Select the PBF directly. You can also use a WGS84 **.geojson** file with line features and OpenStreetMap highway tags. |
| Contours from elevation | Open [Viewfinder Panoramas 3 arc-second data](https://www.viewfinderpanoramas.org/Coverage%20map%20viewfinderpanoramas_org3.htm), click the region and extract the ZIP. Select the **.hgt** files listed in Mini_Media together. Keep their names, such as **N39W076.hgt** for the example above. |
| Existing contours | Select **.geojson** or **.json** with WGS84 LineString or MultiLineString features under **Terrain**. These are already drawn at the source interval. GeoJSON coordinates use longitude first, unlike the corner form. |

For automatic downloads the browser requests [OpenFreeMap](https://openfreemap.org/) tiles using [© OpenMapTiles](https://www.openmaptiles.org/) and [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright) data. If a road download fails, Mini_Media can reuse the last downloaded road tiles in this browser when the coverage and zoom match. The preview status says **Cached roads** when this happens. Elevation tiles are also cached when browser storage allows. Export a **.bamap** for a dependable offline copy. Elevation comes from [AWS Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) with [Mapzen source credits](https://github.com/tilezen/joerd/blob/master/docs/attribution.md). These requests disclose the requested tiles or geographic extent to the providers. Mini_Media processes your radio settings and uploaded files locally. No account or separate server setup is required.

**Overview and detail.** Overview holds up to 6 MB and Local detail up to 1.2 MB. Both share storage with the DMR ID database. Large areas show fewer streets, so add a second **Local detail** sheet with a tighter set of corners for a town or trail. The radio selects it at close zoom when it contains the center. For a tilted area, save the corner CSV if you want to edit it later. The radio stores the clipped lines and their rectangular extent.

**Existing maps.** Under **Open an existing sheet or whole region**, choose **Open map file** to keep using an M6–M9 **.bamap** or open an entire regional PBF or GeoJSON. Use **Export built sheet** to save a reusable map. To crop a regional file to the four corners, select it under **Map files** instead.

**Landmarks and backups.** Expand **Landmarks** to enter a name and coordinates or import CSV or GPX waypoints. CSV uses **name, latitude, longitude**. The radio holds 64 programmed landmarks and eight additional marks created on the radio. **Save → Codeplug File (.bin)** keeps both sheets, landmarks and display preferences on the computer.

## Use the radio map

Open **Tools → Map** to center on your current GPS fix and follow movement. While waiting for a fix, the radio shows the fitted sheet. The first valid fix centers the map unless you have already panned or pressed **0**. Panning or fitting pauses GPS following. **0** fits the saved overview to the screen, or the detail map if that is the only sheet. **1** zooms in and **3** zooms out. Use the arrows to pan, or **4/6** for left/right. **5** centers on your GPS position and follows it when a fix is available. If you see **Outside map: 0 Fit**, press **0** to return to the programmed area. At local scale the radio uses the detail sheet when it covers the view center. The map works offline.

Press **OK** to choose a heard station, an uploaded landmark, or a saved mark. With a GPS fix, a dashed line, distance in metres and bearing in degrees point toward the destination. Choosing a live station follows its reports by callsign or ID. The destination survives power-off. Choose **Stop navigation** to clear it. **Mark this point** saves your GPS position. Hold a saved mark to delete it.

The map shows up to eight recently heard stations with positions. For analog APRS and DMR GPS, use the radio’s existing APRS and Position settings. For conventional P25, **Maps → P25 position reporting** enables an interval from 15 seconds to 5 minutes. Select the active P25 channel or a dedicated programmed conventional P25 channel. The P25 engine must be listening on idle conventional P25 for automatic P25 reports. The option defaults to **Off**. Reports use unconfirmed Phase 1 packet data with location SAP 48 and a checksummed NMEA sentence. The radio skips protected P25 channels for these clear location reports. T-REX proprietary beacon, encrypted location and map-file interoperability have not been established.

With GPS enabled, M9 logs movement in a rolling trail of up to 224 points. A partial trail block is checkpointed about once per minute as you move. **Read from Radio → Maps → Export trail GPX** exports the saved trail. Use **Export GPX** or **Export CSV** in Landmarks for programmed waypoints.

The requested display and navigation behaviors were implemented from the demonstrations and project description. Map data is © OpenStreetMap contributors. [T-REX project](https://t-rex-website.onrender.com/index.html) · [OpenStreetMap attribution](https://www.openstreetmap.org/copyright)

## Set the boot image duration

1. Install M9, then open **Mini_Media.html** in desktop Chrome or Edge. Under **Radio programming**, select **Read from Radio** or open a saved codeplug.
2. Go to **Settings menu → Boot image duration**. Choose **Skip image** or **0.5 to 10 seconds** in half-second increments. The default is **1 second**. The **Set boot image duration** button under **Firmware media** opens the same setting.
3. Select **Write to Radio** and power-cycle the radio to see the change. **Save → Codeplug File (.bin)** keeps it in a file for later. You can change the duration without flashing the firmware again.

## Change the startup photo or sounds

**Use your own photo.** With M9 installed, open the matching **Mini_Media.html** in desktop Chrome or Edge. Choose **Radio programming → Read from Radio**, open the **Radio** tab, and choose the original PNG, JPEG or WebP under **Startup image**. The preview shows the scaled photo and colors. Choose **Write to Radio**, wait for verification, and power-cycle. You can change the photo again without reflashing.

**Use the built-in Blue Angel photo.** If an older codeplug photo is installed, go to the same **Startup image** field and choose **Restore built-in startup screen**, then write the codeplug to the radio. Select the **Blue Angel** visual style and set **Boot image duration** above zero.

**Personalize a firmware file.** Open **Firmware media**, select the original M9 binary, choose **Startup photo**, and open your source picture. Select **Save DM-32UV firmware** and install the personalized binary. A programmed codeplug startup image takes precedence. M9 Mini_Media can import media from a personalized M1–M9 binary or a supported UV-5R Mini image. For an older personalized photo, import the original picture again for the best detail.

M9 enlarges the photo to fit the visible screen while preserving its proportions and full color in both day and night modes. A square photo grows from 128 × 128 to **220 × 220**. A photo programmed through the Radio tab can use **220 × 310** pixels. Firmware artwork has **220 × 260** pixels available because it shares the screen with the owner and version lines. Use a vertical photo close to 22∶31 for maximum coverage through the Radio tab. Other shapes leave a margin so the whole picture stays visible. M9 scales existing M8 codeplug photos automatically. If your custom picture was embedded only in your old firmware, import it before flashing the new personalized file.

The other media slots hold a startup sound, four keypad sounds, incoming and delivered text sounds, and four FM roger tones. Local recordings are resampled to 4 kHz to fit program flash. Choose **Key sound** or **FM roger** inside Mini TEXT.


## Troubleshooting

| Symptom | What to check |
| --- | --- |
| My previous startup photo still appears | A codeplug startup image takes precedence over the firmware photo. Reset or replace the photo in the Radio tab, then write to the radio. |
| The editor cannot connect | Open the downloaded HTML in desktop Chrome or Edge. Close other programs using the programming cable, power on the radio, and select its port. |
| FM works but AMBE digital voice is silent | Check the matching codec step in the flasher, then confirm channel mode and signaling settings. Keep the original radio backup for recovery. |
| A Mini text never shows **Delivered** | Open Mini TEXT on both radios, confirm matching analog simplex settings, and try a short preset with scanning and dual watch off. The native Messages inbox handles DMR/APRS. |
| The map shows **No base map** | Read the radio in M9 Mini_Media, open **Maps**, and check both slots. If empty, enter four corners and choose **Download & build map**, or open a saved sheet. Once the preview shows the map, choose **Write to radio** and wait for verification. Reopen **Tools → Map**. |
| The map shows **Outside map: 0 Fit**, or the preview was panned away | Press **0** on the radio or choose **Fit map** in Mini_Media. Use **5** when you want to follow your GPS position. |
| The map shows roads but no navigation bearing | Enable GPS, obtain a fix, then choose a destination with **OK**. A peer needs to send a supported position report to appear. |
| The street or terrain download fails | Use **Map files** for the missing source. A failed build leaves your previous map intact. |
| Roads appear without contour lines | Check **Contours** and lower the interval to 5 or 2 metres. Very flat areas can have no crossings. Verify the named .hgt files cover the area. |
| My photo has margins | A square image fills the screen width. Choose a tall portrait in **Radio → Startup image** for more vertical coverage. |
| The map exceeds available flash | Reduce the area or layers, or reduce the DMR ID database. Read the radio first so the editor can check both against its storage. |

## Building from source

For an exact M9 rebuild, unpack the prepared source archive and follow its `BUILD.txt`. It lists the pinned revisions, Linux prerequisites, C-SKY compiler, board flags, and host test commands. The archive also explains how to regenerate Mini_Media with the original release images.

From a repository checkout with the upstream build dependencies and `csky-elf-` toolchain installed, the integration wrapper prepares a dedicated build directory, applies the Blue Angel changes, and builds the DM-32UV image:

```sh
python3 tools/build_mini.py --help
python3 tools/build_mini.py
```

The wrapper prints the application binary path on completion. [Build wrapper](tools/build_mini.py) · [Blue Angel integration](integration/mini/) · [Tests](tests/)

## Verification

Startup photo tests compare every LCD pixel with the expected scaled picture in color, day and night, check the first normal frame after the photo, and exercise both the firmware and codeplug import paths. The M9 binary passed the DM-32UV flasher’s image checks and the firmware task-stack check. Offline browser tests covered channel and zone edits, menu placement, map and display settings, and a simulated radio write/read. A live Wilmington download produced roads and contour lines in both the preview and the simulated LCD. A full Delaware OSM extract was tested as an overview in the editor and the radio renderer. Tests also exercised interrupted map writes, navigation persistence, trail storage, indexed LCD day/night polarity, seven mode colors, Mini TEXT acknowledgments, and P25 location packet encoding and decoding.

Physical LCD readability, GPS performance, RF behavior, and interoperability with T-REX proprietary or encrypted beacons still require hardware testing.

## Credits and license

Blue Angel builds on the DM32-nxdn-p25 multimode project, RadioFoundry, and the UV-5R Mini N40 work. T-REX inspired the map and display workflows. The Blue Angel integration uses GPL-3.0-or-later. RadioFoundry and other bundled components retain their respective licenses. OpenStreetMap contributors provide the underlying street and trail data.

[Project license](LICENSE) · [Component licenses](LICENSES/) · [Original upstream README](README-upstream.md) · [DM32-nxdn-p25](https://github.com/donttellmeimcute/DM32-nxdn-p25) · [RadioFoundry](https://github.com/RadioFoundry/RadioFoundry) · [T-REX](https://t-rex-website.onrender.com/index.html) · [OpenStreetMap attribution](https://www.openstreetmap.org/copyright)
