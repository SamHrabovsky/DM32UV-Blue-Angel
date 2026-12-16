<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
# Blue Angel M8 for the Baofeng DM-32UV

M8 restores full-color startup photos in day and night modes and displays each picture at its encoded dimensions. The ZIP includes the DM-32UV firmware, Mini_Media, and the matching source archive.

## Choose day, night, or mode colors

On the radio, go to **Settings → Display → Theme**. Day uses black text on white. Night monochrome uses white text on black. The original color themes are available in the same list.

In **Mini_Media → Radio programming → Display**, choose the display mode. In color mode, set the Home accent for FM, DMR, P25, NXDN, YSF, M17, or D-STAR. Use **Preview mode** to inspect each color. The radio uses the nearest RGB565 color and keeps channel text legible against its background. **Write to Radio** applies the settings. Power-cycle to load a newly programmed theme.

## Build and program a map

1. Open the M8 **Mini_Media.html** in desktop Chrome or Edge. Under **Radio programming**, choose **Read from Radio** and save a backup. Open **Maps** and leave **Map slot** on **Overview** for your first map.
2. Choose **Open map file** and select your existing M6 **.bamap**, an **.osm.pbf** regional extract, or a **.geojson** or **.json** geographic file. Mini_Media finds the area, prepares the sheet, and shows the roads and trails in the preview. You can pan or zoom, then choose **Fit map** to see the whole sheet again.
3. Choose **Write to radio** on the Maps screen. Confirm the write and wait for verification to finish. On the DM-32UV, open **Tools → Map**. The radio opens centered on the saved map even indoors or with a GPS fix outside its coverage.

**Need map data?** Choose a state under **Download a regional map**, follow its download link, then select the downloaded PBF with **Open map file**. When browser storage permits, Mini_Media keeps the file and offers **Open cached region** for later use. For a small area, expand **Get streets around a location**, enter latitude and longitude, and choose **Load local streets** while online. [Regional map downloads](https://download.geofabrik.de/)

**Optional detail and layers.** For a close-up, switch **Map slot** to **Local detail** and open a second file or load local streets. Under **Area, layers and elevation**, you can narrow an area, select layers and load elevation for contours. Choose **Apply map settings** to rebuild from the geographic source. **Export built sheet** saves a reusable .bamap. Overview holds up to 6 MB and local detail up to 1.2 MB. Both share flash with the DMR ID database.

**Landmarks and backups.** Expand **Landmarks** to enter a name and coordinates or import CSV or GPX waypoints. CSV uses **name, latitude, longitude**. The radio holds 64 programmed landmarks and eight additional marks created on the radio. **Save → Codeplug File (.bin)** keeps both sheets, landmarks and display preferences on the computer.

## Use the radio map

Open **Tools → Map**. **0** fits the saved overview to the screen, or the detail map if that is the only sheet. **1** zooms in and **3** zooms out. Use the arrows to pan, or **4/6** for left/right. **5** centers on your GPS position and follows it when a fix is available. If you see **Outside map: 0 Fit**, press **0** to return to the programmed area. At local scale the radio uses the detail sheet when it covers the view center. The map works offline.

Press **OK** to choose a heard station, an uploaded landmark, or a saved mark. With a GPS fix, a dashed line, distance in metres and bearing in degrees point toward the destination. Choosing a live station follows its reports by callsign or ID. The destination survives power-off. Choose **Stop navigation** to clear it. **Mark this point** saves your GPS position. Hold a saved mark to delete it.

The map shows up to eight recently heard stations with positions. For analog APRS and DMR GPS, use the radio’s existing APRS and Position settings. For conventional P25, **Maps → P25 position reporting** enables an interval from 15 seconds to 5 minutes. Select the active P25 channel or a dedicated programmed conventional P25 channel. The P25 engine must be listening on idle conventional P25 for automatic P25 reports. The option defaults to **Off**. Reports use unconfirmed Phase 1 packet data with location SAP 48 and a checksummed NMEA sentence. The radio skips protected P25 channels for these clear location reports. T-REX proprietary beacon, encrypted location and map-file interoperability have not been established.

With GPS enabled, M8 logs movement in a rolling trail of up to 224 points. A partial trail block is checkpointed about once per minute as you move. **Read from Radio → Maps → Export trail GPX** exports the saved trail. Use **Export GPX** or **Export CSV** in Landmarks for programmed waypoints.

The requested display and navigation behaviors were implemented from the demonstrations and project description. Map data is © OpenStreetMap contributors. [T-REX project](https://t-rex-website.onrender.com/index.html) · [OpenStreetMap attribution](https://www.openstreetmap.org/copyright)

## Scroll through channels in a zone

On the Home screen, **Down** selects the next channel in the zone’s programmed order. **Up** selects the previous channel. From channel 1, Up wraps to the last channel and Down selects channel 2. This also applies to a channel pane in dual watch. The channel knob, VFO tuning, menu navigation and the separate zone or talk-target assignments keep their existing behavior.

## Set the boot image duration

1. Install M8, then open **Mini_Media.html** in desktop Chrome or Edge. Under **Radio programming**, select **Read from Radio** or open a saved codeplug.
2. Go to **Settings menu → Boot image duration**. Choose **Skip image** or **0.5 to 10 seconds** in half-second increments. The default is **1 second**. The **Set boot image duration** button under **Firmware media** opens the same setting.
3. Select **Write to Radio** and power-cycle the radio to see the change. **Save → Codeplug File (.bin)** keeps it in a file for later. You can change the duration without flashing the firmware again.

## Move a Tools action to the main menu

1. Install the included M8 firmware on the DM-32UV and open **Mini_Media.html** in desktop Chrome or Edge. Under **Radio programming**, choose **Read from Radio**, or choose **Open File** for an existing codeplug.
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

| Feature | What M8 provides |
| --- | --- |
| Digital voice | D-STAR DV simplex, M17 with Codec 2, YSF C4FM V/D-1, DN and VW, conventional NXDN48 and NXDN96, P25 Phase 1 conventional and trunked operation, and DMR voice, contacts and talkgroups. D-STAR and M17 are experimental upstream. YSF voice and P25 trunking still need on-air checks on this build. |
| Analog | FM voice, CTCSS/DCS, channel and VFO scanning, broadcast FM, and receive-only AM including aviation. |
| DM-32UV controls | The DM-32UV menus, programmable keys, GPS/APRS and radio programming interface come from the multimode project. Factory key assignments and saved codeplugs can differ. |
| Programmable storage | Up to 1,024 channels, 68 zones and 1,024 editable contacts. The callsign lookup database is separate. Baofeng advertises 4,000 channels, 250 zones and 50,000 digital contacts for factory firmware. |
| Other factory functions | M8 has no established equivalent for the ten-hour recorder, fall alarm or automatic NOAA weather alert. DMR replay handles recent audio. Factory feature parity is incomplete. |
| Mini differences | Mini TEXT keeps 12 recent entries, compared with 256 on N40. Text transmissions use the DM-32UV's lowest calibrated power. The fresh display setting dims after 5 seconds and turns off after 10. The DM-32UV uses its own keypad layout, battery display and channel editor. |

Use the factory firmware if you need the recorder, fall alarm, weather alerts or full factory codeplug capacity. The upstream project keeps D-STAR in this configuration with the embedded HTTP service and single-frequency repeater switched off. [Factory specifications](https://www.baofengradio.com/products/dm-32uv) · [Multimode firmware and current RF test notes](https://github.com/donttellmeimcute/DM32-nxdn-p25/tree/9869ba4dbf5add101c35e22b0d339fbf16e04f46)

## Install on a DM-32UV

1. Save the factory codeplug and a full backup for this specific radio. Keep the backup and the original firmware on your computer. Check the radio model and hardware revision against the flasher's identification.
2. Open the flasher in desktop Chrome or Edge, select **Baofeng DM-32UV**, and choose **Use my own firmware build**. Select `DM32UV-Blue-Angel-M8.bin` from the extracted package. Use the file's SHA-256 in `SHA256SUMS.txt` to verify the original download. [DM-32UV web flasher](https://donttellmeimcute.github.io/dm32-web-cps-flasher/en/flash/index.html)
3. Follow the flasher's backup and codec steps. The package contains a codec-free application. Keep the DM-32UV's own AMBE codec or let the flasher extract the matching codec from your factory file. Digital modes that use AMBE need that step for voice.
4. On first boot, check the build ID **9869ba4d-Mini8** in the radio information. To activate the theme on an existing setup, choose **Blue Angel** under **Settings → Display → Visual style**, with the dark theme and default accent. A previously installed custom startup picture takes priority.
5. Program DM-32UV channels, zones, contacts and talkgroups in Mini_Media under **Radio programming**. For recovery, use the flasher's restore option with this radio's saved backup. [DM-32UV codeplug editor](https://donttellmeimcute.github.io/dm32-web-cps-flasher/en/codeplug/)

## Exchange a text with the Mini

1. Select the same analog FM simplex frequency on both radios. Turn off scanning, dual watch and repeater offset. Use a frequency on which both radios may transmit. For the first check, use a plain channel with no tone squelch.
2. Open **Mini TEXT** from your selected menu on the DM-32UV and **Menu → TEXT** on the N40 Mini. Leave both apps open. On the DM-32UV, select **Write message** or a preset. Hold **OK** on a preset to edit it.
3. Send a short message and wait for **Delivered**. That status requires a matching reply from the receiving radio. Send a reply from the Mini, then try a message longer than 25 characters to check both fragments. The maximum is 50 characters.
4. Back out of the text app to resume voice operation. Use the DM-32UV's normal **Messages** menu for DMR messaging.

**Search** opens the DM-32UV's Monitor Scan. **ScanQT** reads a tone on the tuned analog frequency. **Fox Hunt** displays current and peak signal strength. Select the distance to a known transmitter, then **Set reference**. The estimated range depends on antenna orientation, terrain and reflections.

## Change the startup photo or sounds

**Use your own photo.** With M8 installed, open the matching **Mini_Media.html** in desktop Chrome or Edge. Choose **Radio programming → Read from Radio**, open the **Radio** tab, and choose the original PNG, JPEG or WebP under **Startup image**. The preview shows the encoded dimensions and colors. Choose **Write to Radio**, wait for verification, and power-cycle. You can change the photo again without reflashing.

**Use the built-in Blue Angel photo.** If an older codeplug photo is installed, go to the same **Startup image** field and choose **Restore built-in startup screen**, then write the codeplug to the radio. Select the **Blue Angel** visual style and set **Boot image duration** above zero.

**Personalize a firmware file.** Open **Firmware media**, select the original M8 binary, choose **Startup photo**, and open your source picture. Select **Save DM-32UV firmware** and install the personalized binary. A programmed codeplug startup image takes precedence. M8 Mini_Media can import media from a personalized M1–M8 binary or a supported UV-5R Mini image. For an older personalized photo, import the original picture again for the best detail.

The radio centers the photo at its encoded size and preserves its proportions and color in day and night modes. The stock photo uses its original 128 × 128 pixels. New pictures can occupy up to 220 × 260 pixels if they compress into the slot. Detailed photographs may have smaller encoded dimensions. The preview shows the result before you write.

The other media slots hold a startup sound, four keypad sounds, incoming and delivered text sounds, and four FM roger tones. Local recordings are resampled to 4 kHz to fit program flash. Choose **Key sound** or **FM roger** inside Mini TEXT.


## Source and verification

The source archive contains the prepared DM-32UV firmware tree, the FreeRTOS sources used for this board, the Mini text, history and menu tests, licensing notices and offline build instructions. The separate integration project includes `tools/build_mini.py` for preparing the source from the pinned upstream revisions. N40 media and protocol code are distributed under their original GPL terms. Original RadioFoundry and third-party copyright and license notices accompany the source.

The software tests check N40 packet bytes, 126 simulated receive conditions, damaged frame rejection, two-part messages, wrong or lost replies, duplicate suppression, transmit inhibit and return to FM. The message-history tests also cover a full journal, a failed storage write and power cycling. Upstream host tests passed for D-STAR framing, DMR error correction, M17, NXDN, YSF, P25 conventional and the P25 trunking follower. RF deviation, first-key-up timing, microphone audio and sensitivity still require physical measurement.

M5 tests exercised all 11 Tools actions, standalone Mini TEXT and the native Messages inbox. The tests covered numbered shortcuts, a long press on Scan, the RX past bands toggle, an empty Tools menu and malformed menu data. Offline Chrome tests covered moving actions in both directions, reordering them, undo and redo, saving and reopening files, and a simulated DM-32UV write and read. The M5 host tests also checked wraparound using nonconsecutive channel numbers, menu arrows, the encoder, VFO, dual watch, and all 21 boot image choices. The editor tests carried a 3.5-second setting through a saved file and a simulated radio. 

The M8 photo tests cover native-size drawing, color in all three display modes, firmware media, codeplug photos, and importing older media. Map checks exercise a real regional OSM PBF, the overview and detail map binary formats, contour geometry, waypoints, trace export, malformed files, palette preferences and simulated radio programming. A host run of the production map code draws both sheets and checks GPS marks, navigation persistence, peer updates and damaged map handling. P25 packet tests check the NAC, source ID, NMEA position and CRC across the actual trellis encoder and decoder. Over-the-air interoperability and physical LCD/GPS behavior still need a DM-32UV hardware test.
