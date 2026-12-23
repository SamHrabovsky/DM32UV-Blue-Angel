<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
# Blue Angel M12 for the Baofeng DM-32UV

M12 adds **2** to open Local detail and **0** to return to Overview. GPS follow now chooses Local detail at your position without requiring repeated zoom presses. The active sheet appears beside the scale. Existing M11 maps work without rebuilding.

## Choose day, night, or mode colors

On the radio, go to **Settings → Display → Theme**. Day uses black text on white. Night monochrome uses white text on black. The original color themes are available in the same list.

In **Mini_Media → Radio programming → Display**, choose the display mode. In color mode, set the Home accent for FM, DMR, P25, NXDN, YSF, M17, or D-STAR. Use **Preview mode** to inspect each color. The radio uses the nearest RGB565 color and keeps channel text legible against its background. **Write to Radio** applies the settings. Power-cycle to load a newly programmed theme.

## Build and program a map

1. Install M12 and open the matching **Mini_Media.html** in desktop Chrome or Edge. Choose **Radio programming → Read from Radio** and save a backup. Open **Maps** and select **Overview**.
2. Enter one **latitude, longitude** pair for each corner in decimal degrees. Use negative numbers for south and west. You can paste a pair into a row, paste all four rows, or choose **Import corners** for a CSV or text file. **Example CSV** downloads a working example. **Save corners** saves your own selection.
3. Choose **Download & build map**. Mini_Media requests road data and terrain elevations, calculates contours at the selected interval (10 m by default), and clips the lines to the four sides. You can change the interval under **Layers and contour spacing**. Flat areas may need a smaller interval.
4. Inspect the preview for roads and contour lines. Pan by dragging, zoom with the buttons, or choose **Fit map**. Shift-drag to select a new rectangle, then rebuild. Editing the form leaves the previous map in place until a build succeeds.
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

**Overview and detail.** Overview holds up to 6 MB and Local detail up to 1.2 MB. Both share storage with the DMR ID database. Large areas show fewer streets, so add a second **Local detail** sheet with a tighter set of corners for a town or trail. Press **2** to fit the local sheet or **5** to follow GPS inside it. For a tilted area, save the corner CSV if you want to edit it later. The radio stores the clipped lines and their rectangular extent.

**Existing maps.** Under **Open an existing sheet or whole region**, choose **Open map file** to keep using an M6–M12 **.bamap** or open an entire regional PBF or GeoJSON. Use **Export built sheet** to save a reusable map. To crop a regional file to the four corners, select it under **Map files** instead.

### Use different detail levels for each map

In **Maps**, choose a slot and expand **Layers and contour spacing**. The summary shows the selected slot, layer count and contour interval. Each slot keeps its own settings while you switch between them. The two shortcuts change the layer checkboxes and leave your interval alone.

| Map slot | Example layers | Example contour interval |
| --- | --- | --- |
| Overview | **Main roads + contours** | 25 m |
| Local detail | **All layers** or select the streets, trails and water you need | 5 m |

1. Select **Overview**, set the larger area and choose its layers and interval. Build the map.
2. Switch to **Local detail**, enter a smaller area, choose its settings and build that map. Check **Contours** to enable the interval field.
3. Inspect the two built sheet summaries beside **Map slot**. Check the map sizes, selected layers and contour intervals. Choose **Write to radio** once to program both sheets. Use **Save → Codeplug File (.bin)** to keep a backup.

Build each changed slot before writing. Mini_Media stores the settings with the built sheet in the codeplug, on the radio and in exported **.bamap** files. Earlier maps keep their layers and existing lines. If the original interval was never stored, the editor starts at 10 m for the next build. Opening an existing map alone does not redraw its contours.

Contour spacing controls lines generated from downloaded elevation data or HGT tiles. Imported contour GeoJSON already contains fixed lines. To combine a regional road file with terrain, use **Map files** and the four corners. Opening a whole region directly uses the selected geographic layers without generating terrain. Colors and waypoints remain shared.

### Customize map colors

Open **Maps → Map colors** below the preview. Choose a swatch and check the lines and legend in the preview. The palette is shared by Overview and Local detail. Use **Write to radio** to install changes on M12. Existing sheets need no download or rebuild.

- **Roads, water and terrain** has separate colors for main roads, minor roads, residential streets, trails and dirt roads, railways, rivers and lakes, streams and creeks, boundaries, cities and towns, emergency services, airports and peaks, and elevation contours.
- **Navigation and GPS** controls the GPS marker, recorded trail, bearing line, heard stations and marks created on the radio. Programmed landmarks have their own colors.
- **Reset** beside a swatch restores that default. **Restore default map colors** clears all 17 overrides. Reset navigation colors follow the radio theme.

Use a color theme to see these shades. Day and Night monochrome keep the high-contrast map. The radio has a limited display palette, so similar shades may look alike. Choose colors that stand out against the background. To add missing features to a sheet, enable the corresponding layers under **Layers and contour spacing** and rebuild.

### Add waypoints and landmarks

1. Under **Maps → Waypoints & landmarks**, choose **New landmark**. Click the preview to place it, or enter latitude and longitude. For a received location, expand **Paste a Mini TEXT GPS message**, enter the message or coordinate pair, and choose **Use coordinates**.
2. Enter a name of up to 15 printable ASCII characters. Choose **square**, **dot**, **diamond**, **triangle**, **plus** or **flag**, a color, and normal or large size. Clear **Show name on map** to hide just the label. You can still choose the destination by name on the radio.
3. Choose **Add landmark**. To edit one, select it in **Saved landmarks**, change its details or click a new position, then choose **Save landmark**. Use **Center** to find it in the preview or **Remove** to delete it.
4. Choose **Write to radio** and wait for verification. On the radio, open **Tools → Map**, press **OK**, and choose a destination. Both sheets share up to 64 programmed landmarks. The radio can store eight additional marks.

**Import or export landmarks** accepts GPX waypoints or CSV. Only the first three CSV columns are required. Blue Angel preserves marker styles in its CSV and GPX exports. Other GPX software may discard styling.

```csv
name,latitude,longitude,color,shape,size,showLabel
Base,39.74300,-75.54990,#ffdf21,flag,large,true
Meet,39.74230,-75.54460,#22ffff,diamond,normal,false
```

Use **Save → Codeplug File (.bin)** for a backup of both sheets, programmed landmarks, map colors and display preferences. A **.bamap** contains a single base sheet. Keep a codeplug backup before using an earlier editor, which may discard M12 colors and styles.

## Use the radio map

The top strip on the overview and detail sheets shows the enabled Mini_Media map keys. With all five enabled, **Main roads** shortens to **Main** to fit the screen.

| Default color | Map key |
| --- | --- |
| Orange | Main roads |
| Gray | Streets |
| Green | Trails |
| Blue | Water |
| Brown | Contours |

The swatches use the same palette as the lines on the map. Day and night monochrome modes keep the labels and use the selected contrast. The **GPS** marker stays at your position. While waiting for a fix, **No GPS** appears beside the scale. **No base map**, **Tile error** or **Outside map: 0 Fit** temporarily replaces the legend when needed.

### Switch between Overview and Local detail

Open **Tools → Map**. The legend follows the active sheet. The scale line says **Overview** or **Local**. During navigation, the destination and bearing use that line instead.

| Key | What it does |
| --- | --- |
| **2** | Fit the entire Local detail map, even without a GPS fix or when you are outside its boundaries. |
| **0** | Fit Overview. If only Local detail is installed, fit that sheet. |
| **5** | Center on your current fix and follow movement. A fix inside Local detail selects it at a local scale. |
| **1 / 3** | Zoom in / out. The switch between sheets depends on the size of your Local detail area. |
| **Arrows**, **4 / 6** | Pan. The radio switches to Overview when you leave Local detail coverage. |
| **OK** | Choose a destination, manage navigation or save a GPS mark. |

With a fix inside the local area, the map opens on Local detail. While waiting for GPS, it shows the fitted Overview if available. Panning or pressing **0** or **2** pauses follow so the next GPS update will not move your view. Press **5** to resume. Zooming out while following lets you see Overview until you zoom in, press **5** or re-enter the local area.

### Check a missing local map

If **2** displays **No local map**, the radio could not find a usable Local detail sheet. In M12 Mini_Media, choose **Read from Radio** and open **Maps**. The two lines beside **Map slot** show what is stored in the codeplug. A size and a layer count confirm a built sheet. **No built sheet** means that slot is empty.

Select **Local detail**, set its corners and layers, and choose **Download & build map** or **Build with selected files**. Check that both summaries show a size, then **Write to radio** and wait for verification. Reopen the radio map and press **2**. If the label says **Local** but a street is missing, check the street layer and try a smaller area or a regional PBF. To see both maps at the same position, use overlapping areas. The map works offline.

Press **OK** to choose a heard station, an uploaded landmark, or a saved mark. With a GPS fix, a dashed line, distance in metres and bearing in degrees point toward the destination. Choosing a live station follows its reports by callsign or ID. The destination survives power-off. Choose **Stop navigation** to clear it. **Mark this point** saves your GPS position. Hold a saved mark to delete it.

The map shows up to eight recently heard stations with positions. For analog APRS and DMR GPS, use the radio’s existing APRS and Position settings. For conventional P25, **Maps → P25 position reporting** enables an interval from 15 seconds to 5 minutes. Select the active P25 channel or a dedicated programmed conventional P25 channel. The P25 engine must be listening on idle conventional P25 for automatic P25 reports. The option defaults to **Off**. Reports use unconfirmed Phase 1 packet data with location SAP 48 and a checksummed NMEA sentence. The radio skips protected P25 channels for these clear location reports. T-REX proprietary beacon, encrypted location and map-file interoperability have not been established.

With GPS enabled, M12 logs movement in a rolling trail of up to 224 points. A partial trail block is checkpointed about once per minute as you move. **Read from Radio → Maps → Export trail GPX** exports the saved trail. Use **Export GPX** or **Export CSV** under **Waypoints & landmarks** for programmed waypoints.

The requested display and navigation behaviors were implemented from the demonstrations and project description. Map data is © OpenStreetMap contributors. [T-REX project](https://t-rex-website.onrender.com/index.html) · [OpenStreetMap attribution](https://www.openstreetmap.org/copyright)

## Scroll through channels in a zone

On the Home screen, **Down** selects the next channel in the zone’s programmed order. **Up** selects the previous channel. From channel 1, Up wraps to the last channel and Down selects channel 2. This also applies to a channel pane in dual watch. The channel knob, VFO tuning, menu navigation and the separate zone or talk-target assignments keep their existing behavior.

## Set the boot image duration

1. Install M12, then open **Mini_Media.html** in desktop Chrome or Edge. Under **Radio programming**, select **Read from Radio** or open a saved codeplug.
2. Go to **Settings menu → Boot image duration**. Choose **Skip image** or **0.5 to 10 seconds** in half-second increments. The default is **1 second**. The **Set boot image duration** button under **Firmware media** opens the same setting.
3. Select **Write to Radio** and power-cycle the radio to see the change. **Save → Codeplug File (.bin)** keeps it in a file for later. You can change the duration without flashing the firmware again.

## Move a Tools action to the main menu

1. Install the included M12 firmware on the DM-32UV and open **Mini_Media.html** in desktop Chrome or Edge. Under **Radio programming**, choose **Read from Radio**, or choose **Open File** for an existing codeplug.
2. Open **Settings menu**. Under **Main menu**, select **Mini TEXT** or another action in **Inside Tools** and click **Move to main menu**. If Mini TEXT currently appears only inside Messages, use **Show Mini TEXT in → Main menu**.
3. Select an action in **On the main menu** and use **Move up** or **Move down** to order the moved actions. **Move back to Tools** returns it to Tools. **Undo** and **Redo** also work.
4. Choose **Write to Radio** to apply the layout, or **Save → Codeplug File (.bin)** to keep a copy. On the radio, open the main menu and scroll past **Settings**. The first three moved actions also open with **8**, **9** and **0**.

Existing codeplugs keep their M3 choices until edited. Moving Mini TEXT with the move button gives it one location. Choose **Main menu and Messages** if you also want a shortcut inside the inbox.

## Program channels, zones and Settings

1. Extract the release ZIP and open **Mini_Media.html** in desktop Chrome or Edge. In **Radio programming**, choose **Read from Radio** to start from this radio, or **Open File** to load a saved codeplug. Use **Save** to keep a backup.
2. In **Channels**, choose **Add** or edit an existing channel. Double-click a cell to change its name or frequencies. Use the row's edit button for its full analog or digital settings.
3. In **Zones**, add or rename a zone. Open its membership editor, add channels, and use **Move up** or **Move down** to arrange how they appear on the radio. Save the membership dialog.
4. In **Settings menu**, select a category and move it up or down. To regroup a setting, select it, choose its destination, and click **Move setting**. You can also reorder settings within a category. **Undo**, **Redo** and **Restore default layout** are available. The radio applies its normal hardware and feature visibility rules.
5. Choose **Save → Codeplug File (.bin)** to keep an edited file, or **Write to Radio** to apply it. With M2 or later installed, open **Settings** on the radio to see the new order. Channels and zones can also be programmed while running M1. Custom Settings order requires M2 or later. Mini TEXT placement inside Messages requires M3 or later. Moving Tools actions onto the main menu requires M4.

## Before installing

| Feature | What M12 provides |
| --- | --- |
| Digital voice | D-STAR DV simplex, M17 with Codec 2, YSF C4FM V/D-1, DN and VW, conventional NXDN48 and NXDN96, P25 Phase 1 conventional and trunked operation, and DMR voice, contacts and talkgroups. D-STAR and M17 are experimental upstream. YSF voice and P25 trunking still need on-air checks on this build. |
| Analog | FM voice, CTCSS/DCS, channel and VFO scanning, broadcast FM, and receive-only AM including aviation. |
| DM-32UV controls | The DM-32UV menus, programmable keys, GPS/APRS and radio programming interface come from the multimode project. Factory key assignments and saved codeplugs can differ. |
| Programmable storage | Up to 1,024 channels, 68 zones and 1,024 editable contacts. The callsign lookup database is separate. Baofeng advertises 4,000 channels, 250 zones and 50,000 digital contacts for factory firmware. |
| Other factory functions | M12 has no established equivalent for the ten-hour recorder, fall alarm or automatic NOAA weather alert. DMR replay handles recent audio. Factory feature parity is incomplete. |
| Mini differences | Mini TEXT keeps 12 recent entries, compared with 256 on N40. Text transmissions use the DM-32UV's lowest calibrated power. The fresh display setting dims after 5 seconds and turns off after 10. The DM-32UV uses its own keypad layout, battery display and channel editor. |

Use the factory firmware if you need the recorder, fall alarm, weather alerts or full factory codeplug capacity. The upstream project keeps D-STAR in this configuration with the embedded HTTP service and single-frequency repeater switched off. [Factory specifications](https://www.baofengradio.com/products/dm-32uv) · [Multimode firmware and current RF test notes](https://github.com/donttellmeimcute/DM32-nxdn-p25/tree/9869ba4dbf5add101c35e22b0d339fbf16e04f46)

## Install on a DM-32UV

1. Save the factory codeplug and a full backup for this specific radio. Keep the backup and the original firmware on your computer. Check the radio model and hardware revision against the flasher's identification.
2. To keep a photo or sounds embedded in a custom M11 binary, first open the stock M12 file in **Mini_Media → Firmware media**, choose **Load previous media** with the custom M11 file, and save a personalized M12 image. Open the flasher in desktop Chrome or Edge, select **Baofeng DM-32UV**, and choose **Use my own firmware build**. Select `DM32UV-Blue-Angel-M12.bin` from the extracted package or your personalized M12 image. Use the file's SHA-256 in `SHA256SUMS.txt` to verify the original download. [DM-32UV web flasher](https://donttellmeimcute.github.io/dm32-web-cps-flasher/en/flash/index.html)
3. Follow the flasher's backup and codec steps. The package contains a codec-free application. Keep the DM-32UV's own AMBE codec or let the flasher extract the matching codec from your factory file. Digital modes that use AMBE need that step for voice.
4. On first boot, check the build ID **9869ba4d-Mini12** in the radio information. To activate the theme on an existing setup, choose **Blue Angel** under **Settings → Display → Visual style**, with the dark theme and default accent. A previously installed custom startup picture takes priority.
5. Program DM-32UV channels, zones, contacts and talkgroups in Mini_Media under **Radio programming**. For recovery, use the flasher's restore option with this radio's saved backup. [DM-32UV codeplug editor](https://donttellmeimcute.github.io/dm32-web-cps-flasher/en/codeplug/)

## Exchange a text with the Mini

1. Select the same analog FM simplex frequency on both radios. Turn off scanning, dual watch and repeater offset. Use a frequency on which both radios may transmit. For the first check, use a plain channel with no tone squelch.
2. Open **Mini TEXT** from your selected menu on the DM-32UV and **Menu → TEXT** on the N40 Mini. Leave both apps open. On the DM-32UV, select **Write message** or a preset. Hold **OK** on a preset to edit it.
3. Send a short message and wait for **Delivered**. That status requires a matching reply from the receiving radio. Send a reply from the Mini, then try a message longer than 25 characters to check both fragments. The maximum is 50 characters.
4. Back out of the text app to resume voice operation. Use the DM-32UV's normal **Messages** menu for DMR messaging.

### Send your position by Mini TEXT

1. Enable GPS on the DM-32UV and wait for a fix. Set up both radios for Mini TEXT as described above.
2. Choose **Mini TEXT → Send GPS**. The editor opens with a snapshot of your position, for example `GPS 39.74051,-75.54700`. Latitude comes first. South and west use a minus sign. This fits in one Mini TEXT packet. You may add a space and a short note, up to 50 characters total.
3. Check the coordinates and press **OK** to send, or back out to cancel. This sends your position in plain text over the air. Anyone monitoring the channel with a compatible receiver could read it.
4. The Mini shows the coordinates as a normal N40 text. **Delivered** means the DM-32UV received the reply. To save the location on your map, paste or type the text into **Mini_Media → Maps → Waypoints & landmarks → Paste a Mini TEXT GPS message**.

The draft keeps the coordinates you reviewed. It expires after 60 seconds and needs an active fix when you send. If you see **GPS fix needed** or **GPS expired. Try again**, wait for a fix and select **Send GPS** again. Selecting the menu item alone never transmits.

**Search** opens the DM-32UV's Monitor Scan. **ScanQT** reads a tone on the tuned analog frequency. **Fox Hunt** displays current and peak signal strength. Select the distance to a known transmitter, then **Set reference**. The estimated range depends on antenna orientation, terrain and reflections.

## Change the startup photo or sounds

**Use your own photo.** With M12 installed, open the matching **Mini_Media.html** in desktop Chrome or Edge. Choose **Radio programming → Read from Radio**, open the **Radio** tab, and choose the original PNG, JPEG or WebP under **Startup image**. The preview shows the scaled photo and colors. Choose **Write to Radio**, wait for verification, and power-cycle. You can change the photo again without reflashing.

**Use the built-in Blue Angel photo.** If an older codeplug photo is installed, go to the same **Startup image** field and choose **Restore built-in startup screen**, then write the codeplug to the radio. Select the **Blue Angel** visual style and set **Boot image duration** above zero.

**Personalize a firmware file.** Open **Firmware media**, select the original M12 binary, choose **Startup photo**, and open your source picture. Select **Save DM-32UV firmware** and install the personalized binary. A programmed codeplug startup image takes precedence. M12 Mini_Media can import media from a personalized M1–M12 binary or a supported UV-5R Mini image. For an older personalized photo, import the original picture again for the best detail.

M12 enlarges the photo to fit the visible screen while preserving its proportions and full color in both day and night modes. A square photo grows from 128 × 128 to **220 × 220**. A photo programmed through the Radio tab can use **220 × 310** pixels. Firmware artwork has **220 × 260** pixels available because it shares the screen with the owner and version lines. Use a vertical photo close to 22∶31 for maximum coverage through the Radio tab. Other shapes leave a margin so the whole picture stays visible. M12 scales existing M8–M11 codeplug photos automatically. If your custom picture was embedded only in your old firmware, import it before flashing the new personalized file.

The other media slots hold a startup sound, four keypad sounds, incoming and delivered text sounds, and four FM roger tones. Local recordings are resampled to 4 kHz to fit program flash. Choose **Key sound** or **FM roger** inside Mini TEXT.


## Source and verification

The source archive contains the prepared DM-32UV firmware tree, the FreeRTOS sources used for this board, the Mini text, history and menu tests, licensing notices and offline build instructions. The separate integration project includes `tools/build_mini.py` for preparing the source from the pinned upstream revisions. N40 media and protocol code are distributed under their original GPL terms. Original RadioFoundry and third-party copyright and license notices accompany the source.

The software tests check N40 packet bytes, 126 simulated receive conditions, damaged frame rejection, two-part messages, wrong or lost replies, duplicate suppression, transmit inhibit and return to FM. The message-history tests also cover a full journal, a failed storage write and power cycling. Upstream host tests passed for D-STAR framing, DMR error correction, M17, NXDN, YSF, P25 conventional and the P25 trunking follower. RF deviation, first-key-up timing, microphone audio and sensitivity still require physical measurement.

M5 tests exercised all 11 Tools actions, standalone Mini TEXT and the native Messages inbox. The tests covered numbered shortcuts, a long press on Scan, the RX past bands toggle, an empty Tools menu and malformed menu data. Offline Chrome tests covered moving actions in both directions, reordering them, undo and redo, saving and reopening files, and a simulated DM-32UV write and read. The M5 host tests also checked wraparound using nonconsecutive channel numbers, menu arrows, the encoder, VFO, dual watch, and all 21 boot image choices. The editor tests carried a 3.5-second setting through a saved file and a simulated radio. 

M12 tests check the two sheets with different layer selections and contour intervals from a simulated radio readback. They also cover GPS drafts, waypoint symbols, all 17 map colors, and the size and colors of all 31 legend combinations, GPS markers and map warnings. The photo tests cover proportional scaling and interpolation, color in all three display modes, firmware media, codeplug photos, and importing older media. Map checks exercise a four-corner build with downloaded roads and elevation, a real regional OSM PBF, the overview and detail map binary formats, contour geometry, waypoints, trace export, malformed files, palette preferences and simulated radio programming. A host run of the production map code draws both sheets and checks GPS marks, navigation persistence, peer updates and damaged map handling. P25 packet tests check the NAC, source ID, NMEA position and CRC across the actual trellis encoder and decoder. Over-the-air interoperability and physical LCD/GPS behavior still need a DM-32UV hardware test.
