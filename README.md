# Blue Angel M10 for the Baofeng DM-32UV

Blue Angel is multimode firmware for the **Baofeng DM-32UV**. It includes offline GPS maps, customizable menus and display colors, and Mini TEXT messaging with a UV-5R Mini running N40. The UV-5R Mini uses its own firmware.

**M10** · Build `9869ba4d-Mini10` · [Installation](#installation-and-recovery) · [Radio programming](#program-channels-zones-and-settings) · [Map setup](#build-and-program-a-map) · [Map legend and controls](#use-the-radio-map) · [Mini TEXT](#exchange-a-text-with-the-mini) · [Troubleshooting](#troubleshooting) · [Build from source](#building-from-source)

## New in M10

Open **Tools → Map** to see the Mini_Media color legend in place of the old **Overview GPS** heading. It updates with the active sheet and its enabled layers. The GPS marker stays on the map.

**Upgrading from M9?** Your saved maps work in M10 without rebuilding. Back up your codeplug, install the M10 firmware, and use the matching Mini_Media for future edits.

## Files you need

| File | Use |
| --- | --- |
| [M10 firmware](DM32UV-Blue-Angel-M10.bin) | Load this application into the DM-32UV web flasher. |
| [Mini_Media.html](Mini_Media.html) | Download the HTML file and open it locally in desktop Chrome or Edge. GitHub displays the source when you browse the file. |
| [M10 source archive](DM32UV-Blue-Angel-M10-source.tar.gz) | Prepared firmware tree, editor sources, tests, and build instructions. |
| [User guide](BLUE-ANGEL.md) | Detailed instructions for setup, maps, Mini TEXT and media. |
| [Release checksums](SHA256SUMS.txt) | Verify the downloaded binary and companion files. |

On GitHub, open a file above and choose **Download raw file** to save it. You can also use **Code → Download ZIP** and extract the files before opening them.

The firmware image and a saved codeplug both use the `.bin` extension. The web flasher installs the firmware image. Mini_Media opens and writes the codeplug, which holds your programmed channels and settings.

## Features and compatibility

| Feature | What M10 provides |
| --- | --- |
| Digital voice | D-STAR DV simplex, M17 with Codec 2, YSF C4FM V/D-1, DN and VW, conventional NXDN48 and NXDN96, P25 Phase 1 conventional and trunked operation, and DMR voice, contacts and talkgroups. D-STAR and M17 are experimental upstream. YSF voice and P25 trunking still need on-air checks on this build. |
| Analog | FM voice, CTCSS/DCS, channel and VFO scanning, broadcast FM, and receive-only AM including aviation. |
| Offline maps | Build a road and contour map from four corners in Mini_Media. Follow GPS, pan and zoom, save landmarks and export your trail. The M10 legend identifies the enabled layers. |
| DM-32UV controls | The DM-32UV menus, programmable keys, GPS/APRS and radio programming interface come from the multimode project. Factory key assignments and saved codeplugs can differ. |
| Programmable storage | Up to 1,024 channels, 68 zones and 1,024 editable contacts. The callsign lookup database is separate. Baofeng advertises 4,000 channels, 250 zones and 50,000 digital contacts for factory firmware. |
| Other factory functions | M10 has no established equivalent for the ten-hour recorder, fall alarm or automatic NOAA weather alert. DMR replay handles recent audio. Factory feature parity is incomplete. |
| Mini differences | Mini TEXT keeps 12 recent entries, compared with 256 on N40. Text transmissions use the DM-32UV's lowest calibrated power. The fresh display setting dims after 5 seconds and turns off after 10. The DM-32UV uses its own keypad layout, battery display and channel editor. |

Use the factory firmware if you need the recorder, fall alarm, weather alerts or full factory codeplug capacity. The upstream project keeps D-STAR in this configuration with the embedded HTTP service and single-frequency repeater switched off. [Factory specifications](https://www.baofengradio.com/products/dm-32uv) · [Multimode firmware and current RF test notes](https://github.com/donttellmeimcute/DM32-nxdn-p25/tree/9869ba4dbf5add101c35e22b0d339fbf16e04f46)

## Installation and recovery

1. Save the factory codeplug and a full backup for this specific radio. Keep the backup and the original firmware on your computer. Check the radio model and hardware revision against the flasher's identification.
2. Open the flasher in desktop Chrome or Edge, select **Baofeng DM-32UV**, and choose **Use my own firmware build**. Verify the downloaded binary against [SHA256SUMS.txt](SHA256SUMS.txt), then select `DM32UV-Blue-Angel-M10.bin`. [DM-32UV web flasher](https://donttellmeimcute.github.io/dm32-web-cps-flasher/en/flash/index.html)
3. Follow the flasher's backup and codec steps. The package contains a codec-free application. Keep the DM-32UV's own AMBE codec or let the flasher extract the matching codec from your factory file. Digital modes that use AMBE need that step for voice.
4. On first boot, check the build ID **9869ba4d-Mini10** in the radio information. To activate the theme on an existing setup, choose **Blue Angel** under **Settings → Display → Visual style**, with the dark theme and default accent. A previously installed custom startup picture takes priority.
5. Program DM-32UV channels, zones, contacts and talkgroups in Mini_Media under **Radio programming**. For recovery, use the flasher's restore option with this radio's saved backup. [DM-32UV codeplug editor](https://donttellmeimcute.github.io/dm32-web-cps-flasher/en/codeplug/)

On Windows, run this command in the folder containing the downloaded firmware. Compare the result with the first line of [SHA256SUMS.txt](SHA256SUMS.txt) before flashing.

```powershell
Get-FileHash .\DM32UV-Blue-Angel-M10.bin -Algorithm SHA256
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

1. Install the included M10 firmware on the DM-32UV and open **Mini_Media.html** in desktop Chrome or Edge. Under **Radio programming**, choose **Read from Radio**, or choose **Open File** for an existing codeplug.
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

1. Install M10 and open the matching **Mini_Media.html** in desktop Chrome or Edge. Choose **Radio programming → Read from Radio** and save a backup. Open **Maps** and select **Overview**.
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

**Existing maps.** Under **Open an existing sheet or whole region**, choose **Open map file** to keep using an M6–M10 **.bamap** or open an entire regional PBF or GeoJSON. Use **Export built sheet** to save a reusable map. To crop a regional file to the four corners, select it under **Map files** instead.

**Landmarks and backups.** Expand **Landmarks** to enter a name and coordinates or import CSV or GPX waypoints. CSV uses **name, latitude, longitude**. The radio holds 64 programmed landmarks and eight additional marks created on the radio. **Save → Codeplug File (.bin)** keeps both sheets, landmarks and display preferences on the computer.

## Use the radio map

Open **Tools → Map**. The radio follows your GPS position as soon as it has a fix. While it waits, it shows the whole saved area. Panning or pressing **0** pauses GPS following, even if the first fix arrives later. At close zoom, the radio switches to the detail sheet when it covers the center of the view.

### Map legend

The top of the screen shows a color sample beside each enabled map key. The samples match the lines on the active overview or detail sheet.

| Color | Map key |
| --- | --- |
| Orange | Main roads |
| Gray | Streets |
| Green | Trails |
| Blue | Water |
| Brown | Contours |

With all five keys enabled, **Main roads** shortens to **Main** to fit the display. Day and night monochrome modes keep the labels and use the selected contrast. To change the visible layers, open **Mini_Media → Maps → Layers and contour spacing**, rebuild the sheet, and write it to the radio.

The **GPS** marker shows your position. While waiting for a fix, look for **No GPS** beside the scale. **No base map**, **Tile error** and **Outside map: 0 Fit** temporarily take priority over the legend. See [Troubleshooting](#troubleshooting).

### Map controls

| Key | Action |
| --- | --- |
| **0** | Fit the entire overview, or the detail sheet if it is the only map. |
| **1** / **3** | Zoom in / out. |
| **Arrows** | Pan in the selected direction. |
| **4** / **6** | Pan left / right. |
| **5** | Recenter on the current GPS fix and resume following. |
| **OK** | Open the destination and saved marks menu. |

Choose a heard station, an uploaded landmark, or a saved mark as your destination. With a GPS fix, a dashed line, distance in metres and bearing in degrees point toward the destination. Choosing a live station follows its reports by callsign or ID. The destination survives power-off. Choose **Stop navigation** to clear it. **Mark this point** saves your GPS position. Hold a saved mark to delete it.

The map shows up to eight recently heard stations with positions. For analog APRS and DMR GPS, use the radio’s existing APRS and Position settings. For conventional P25, **Maps → P25 position reporting** enables an interval from 15 seconds to 5 minutes. Select the active P25 channel or a dedicated programmed conventional P25 channel. The P25 engine must be listening on idle conventional P25 for automatic P25 reports. The option defaults to **Off**. Reports use unconfirmed Phase 1 packet data with location SAP 48 and a checksummed NMEA sentence. The radio skips protected P25 channels for these clear location reports. T-REX proprietary beacon, encrypted location and map-file interoperability have not been established.

With GPS enabled, M10 logs movement in a rolling trail of up to 224 points. A partial trail block is checkpointed about once per minute as you move. **Read from Radio → Maps → Export trail GPX** exports the saved trail. Use **Export GPX** or **Export CSV** in Landmarks for programmed waypoints.

The requested display and navigation behaviors were implemented from the demonstrations and project description. Map data is © OpenStreetMap contributors. [T-REX project](https://t-rex-website.onrender.com/index.html) · [OpenStreetMap attribution](https://www.openstreetmap.org/copyright)

## Set the boot image duration

1. Install M10, then open **Mini_Media.html** in desktop Chrome or Edge. Under **Radio programming**, select **Read from Radio** or open a saved codeplug.
2. Go to **Settings menu → Boot image duration**. Choose **Skip image** or **0.5 to 10 seconds** in half-second increments. The default is **1 second**. The **Set boot image duration** button under **Firmware media** opens the same setting.
3. Select **Write to Radio** and power-cycle the radio to see the change. **Save → Codeplug File (.bin)** keeps it in a file for later. You can change the duration without flashing the firmware again.

## Change the startup photo or sounds

**Use your own photo.** With M10 installed, open the matching **Mini_Media.html** in desktop Chrome or Edge. Choose **Radio programming → Read from Radio**, open the **Radio** tab, and choose the original PNG, JPEG or WebP under **Startup image**. The preview shows the scaled photo and colors. Choose **Write to Radio**, wait for verification, and power-cycle. You can change the photo again without reflashing.

**Use the built-in Blue Angel photo.** If an older codeplug photo is installed, go to the same **Startup image** field and choose **Restore built-in startup screen**, then write the codeplug to the radio. Select the **Blue Angel** visual style and set **Boot image duration** above zero.

**Personalize a firmware file.** Open **Firmware media**, select the original M10 binary, choose **Startup photo**, and open your source picture. Select **Save DM-32UV firmware** and install the personalized binary. A programmed codeplug startup image takes precedence. M10 Mini_Media can import media from a personalized M1–M10 binary or a supported UV-5R Mini image. For an older personalized photo, import the original picture again for the best detail.

M10 enlarges the photo to fit the visible screen while preserving its proportions and full color in both day and night modes. A square photo grows from 128 × 128 to **220 × 220**. A photo programmed through the Radio tab can use **220 × 310** pixels. Firmware artwork has **220 × 260** pixels available because it shares the screen with the owner and version lines. Use a vertical photo close to 22∶31 for maximum coverage through the Radio tab. Other shapes leave a margin so the whole picture stays visible. M10 scales existing M8 and M9 codeplug photos automatically. If your custom picture was embedded only in your old firmware, import it before flashing the new personalized file.

The other media slots hold a startup sound, four keypad sounds, incoming and delivered text sounds, and four FM roger tones. Local recordings are resampled to 4 kHz to fit program flash. Choose **Key sound** or **FM roger** inside Mini TEXT.


## Troubleshooting

| Symptom | What to check |
| --- | --- |
| My previous startup photo still appears | A codeplug startup image takes precedence over the firmware photo. Reset or replace the photo in the Radio tab, then write to the radio. |
| The editor cannot connect | Open the downloaded HTML in desktop Chrome or Edge. Close other programs using the programming cable, power on the radio, and select its port. |
| FM works but AMBE digital voice is silent | Check the matching codec step in the flasher, then confirm channel mode and signaling settings. Keep the original radio backup for recovery. |
| A Mini text never shows **Delivered** | Open Mini TEXT on both radios, confirm matching analog simplex settings, and try a short preset with scanning and dual watch off. The native Messages inbox handles DMR/APRS. |
| The legend is missing a layer | Check the active sheet and its enabled layers in Mini_Media. If you changed the settings, rebuild the sheet and write it to the radio. |
| The map shows **Tile error** | Reopen your saved sheet or rebuild it from its source, check the preview, then write it again and wait for verification. |
| The map shows **No base map** | Read the radio in M10 Mini_Media, open **Maps**, and check both slots. If empty, enter four corners and choose **Download & build map**, or open a saved sheet. Once the preview shows the map, choose **Write to radio** and wait for verification. Reopen **Tools → Map**. |
| The map shows **Outside map: 0 Fit**, or the preview was panned away | Press **0** on the radio or choose **Fit map** in Mini_Media. Use **5** when you want to follow your GPS position. |
| The map shows roads but no navigation bearing | Enable GPS, obtain a fix, then choose a destination with **OK**. A peer needs to send a supported position report to appear. |
| The street or terrain download fails | Use **Map files** for the missing source. A failed build leaves your previous map intact. |
| Roads appear without contour lines | Check **Contours** and lower the interval to 5 or 2 metres. Very flat areas can have no crossings. Verify the named .hgt files cover the area. |
| My photo has margins | A square image fills the screen width. Choose a tall portrait in **Radio → Startup image** for more vertical coverage. |
| The map exceeds available flash | Reduce the area or layers, or reduce the DMR ID database. Read the radio first so the editor can check both against its storage. |

## Building from source

Download the [M10 source archive](DM32UV-Blue-Angel-M10-source.tar.gz). It contains the prepared firmware tree, Mini_Media sources, tests and `BUILD.txt`. On Linux, extract it into a separate directory and read the included build instructions.

```sh
mkdir -p blue-angel-m10
tar -xzf DM32UV-Blue-Angel-M10-source.tar.gz -C blue-angel-m10
cd blue-angel-m10
cat BUILD.txt
```

The firmware build requires Python 3, GNU Make, a host C compiler and the RadioFoundry `csky-elf-` toolchain on your `PATH`. Run the board-specific `make` command from `BUILD.txt` inside `radio/`. The application image is `radio/build/dm32/rfoundry_dm32.bin`.

The archive includes `tests/mini_map_assets.mjs` and `tests/mini_map_radio.c` for map and legend checks. Rebuilding Mini_Media requires the original M1 through M10 firmware images. The [ready-to-use editor](Mini_Media.html) is included in this repository.

## Verification

- **Firmware** — The M10 binary passed the DM-32UV flasher’s image checks and the firmware task-stack check. Its SHA-256 is `f4d55f0d78152ef0778ab032e24b7613908ea0d5d8a85e68ce1a64feaf05cbd7`.
- **Map display** — Simulator tests checked all 31 nonempty combinations of the five legend keys at a width of 220 pixels in color, day and night modes. They also checked the GPS marker, map warnings, panning and recentering.
- **Map data** — Tests used an existing M9 map of Wilmington and a regional Delaware OpenStreetMap extract. They covered overview and detail sheets, road and contour rendering, interrupted writes, navigation and trail storage.
- **Editor and media** — Offline browser tests covered channel and zone edits, menu placement, older firmware imports and a simulated radio write and read. Startup photo tests compared every displayed pixel with the expected scaled picture in all three modes.
- **Other features** — Earlier tests covered seven mode colors, Mini TEXT acknowledgments and P25 location packet encoding and decoding.

Physical LCD readability, GPS performance, RF behavior, and interoperability with T-REX proprietary or encrypted beacons still require hardware testing.

## Credits and license

Blue Angel builds on the DM32-nxdn-p25 multimode project, RadioFoundry, and the UV-5R Mini N40 work. T-REX inspired the map and display workflows. The Blue Angel integration uses GPL-3.0-or-later. RadioFoundry and other bundled components retain their respective licenses. OpenStreetMap contributors provide the underlying street and trail data.

The [source archive](DM32UV-Blue-Angel-M10-source.tar.gz) includes the upstream README in `radio/README.md` and component licenses in `radio/LICENSES/`.

[Project license](LICENSE) · [DM32-nxdn-p25](https://github.com/donttellmeimcute/DM32-nxdn-p25) · [RadioFoundry](https://github.com/RadioFoundry/RadioFoundry) · [T-REX](https://t-rex-website.onrender.com/index.html) · [OpenStreetMap attribution](https://www.openstreetmap.org/copyright)
