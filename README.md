# Blue Angel M12 for the Baofeng DM-32UV

Blue Angel is custom multimode firmware for the **Baofeng DM-32UV**. It adds offline GPS maps, Mini TEXT messaging with the UV-5R Mini running N40, and a customizable display and menu layout. The included **Mini_Media** editor runs locally in a desktop browser.

**Build** `9869ba4d-Mini12` · [Downloads](#downloads) · [Installation](#installation-and-recovery) · [Maps](#offline-maps) · [Mini TEXT](#mini-text-and-gps-sharing) · [Troubleshooting](#troubleshooting) · [Full guide](BLUE-ANGEL.md)

> **DM-32UV only.** The UV-5R Mini uses its own firmware. Back up your radio before flashing. The M12 application requires the radio's matching AMBE codec for voice modes that use it.

## What's new in M12

Open **Tools → Map** and press **2** to see Local Detail immediately, even without a GPS fix. Press **0** for Overview or **5** to follow your position. The active sheet name appears beside the scale.

M11 could keep showing Overview until you zoomed in several times. M12 uses the size and coverage of your local map to choose when to switch. Mini_Media also shows a summary of **both built sheets**, so you can check what was saved after reading the radio.

![DM-32UV simulator showing Overview on the left and Local Detail on the right at the same position and zoom](docs/m12-map-comparison.png)

*Same area and zoom in the M12 simulator. Overview shows main roads and contours. Local Detail adds streets, trails and water. Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).*

**Upgrading from M11?** Flash M12 to get the new radio controls. Existing M11 maps work without rebuilding. If you embedded a photo or sounds in your M11 firmware, [transfer your media](#keep-your-custom-photo-and-sounds) before flashing.

## Downloads

Use **Code → Download ZIP** on GitHub and extract it, or open an individual file below and choose **Download raw file**. Save Mini_Media to your computer before opening it.

| File | Purpose |
| --- | --- |
| [DM32UV-Blue-Angel-M12.bin](DM32UV-Blue-Angel-M12.bin) | Stock M12 application for the DM-32UV web flasher |
| [Mini_Media.html](Mini_Media.html) | Program the radio, build maps, edit menus and personalize startup media |
| [BLUE-ANGEL.md](BLUE-ANGEL.md) | Full operating guide, map examples and setup instructions |
| [SHA256SUMS.txt](SHA256SUMS.txt) | Checksums for the five original release files |
| [M12 source archive](DM32UV-Blue-Angel-M12-source.tar.gz) | Firmware tree, editor sources, build instructions and tests |
| [LICENSE](LICENSE) | License for the Blue Angel integration |

## Installation and recovery

1. **Back up your DM-32UV.** Save its original firmware, full radio backup and codeplug. A codeplug contains your settings, channels and other programmed data. Both the application and a codeplug can end in `.bin`, so keep them clearly named.
2. **Verify the stock download** against [SHA256SUMS.txt](SHA256SUMS.txt). If you want to transfer embedded media, do that after checking the original file.
3. Open the [DM-32UV web flasher](https://donttellmeimcute.github.io/dm32-web-cps-flasher/en/flash/index.html) in desktop Chrome or Edge. Connect the programming cable, select **Baofeng DM-32UV** and check the detected model and hardware revision.
4. Choose **Use my own firmware build** and select `DM32UV-Blue-Angel-M12.bin` or your personalized M12 application. Follow the flasher's backup and codec prompts. Keep the radio's AMBE codec or extract the matching codec from its factory file. Let programming and verification finish before disconnecting.
5. Restart the radio and confirm **9869ba4d-Mini12** in radio information. Close the flasher to release the port. In **Mini_Media → Radio programming**, choose **Read from Radio**, then **Save → Codeplug File (.bin)** before editing.

To check the stock firmware on Windows, run this in PowerShell from the download folder.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\DM32UV-Blue-Angel-M12.bin
```

Expected SHA-256 for the original 900,012-byte image is `106ea31cd66eebca5a9f00f99bd600edda411ced9028d703cac0e5a86f55d2e2`. Personalizing the image changes its checksum.

**Recovery.** Use the flasher's restore option with the full backup from this specific radio. Keep the factory codeplug separately for restoring your original programming.

### Keep your custom photo and sounds

In **Mini_Media → Firmware media**, open the original M12 binary. Choose **Load previous media**, select your personalized M11 file, review the preview and choose **Save DM-32UV firmware**. Flash the resulting M12 custom file. The editor can import media from earlier Blue Angel releases as well.

A photo saved in the codeplug takes priority over the embedded photo. To change it without another firmware flash, use **Radio programming → Radio → Startup image**, select a PNG, JPEG or WebP, and write the codeplug. Under **Settings menu → Boot image duration**, choose **Skip image** or 0.5–10 seconds in half-second steps.

## Offline maps

### Build two maps in Mini_Media

1. Read the radio and open **Maps**. Select **Overview**. Enter the top-left, top-right, bottom-left and bottom-right corners as **latitude, longitude** in decimal degrees. South and west are negative. You can also paste all four rows or import a corner CSV.
2. Open **Layers and contour spacing**. Choose the layers and interval for this slot. Select **Download & build map** and check the preview.
3. Switch to **Local detail**. Enter a smaller area of interest and repeat the build with its own layers and spacing. You can also use the same boundaries to compare two levels of detail.
4. Check the size, layer count and interval of each built sheet beside **Map slot**. Choose **Write to radio** once for both sheets. Wait for verification, then open **Tools → Map** on the radio.

| Slot | Maximum size | Suggested starting point |
| --- | --- | --- |
| Overview | 6 MB | **Main roads + contours**, 25 m interval for a wider area |
| Local detail | 1.2 MB | **All layers**, 5 m interval for a town or trail system |

Both sheets share flash storage with the DMR ID database. Large areas can lose smaller features. If roads are missing, try a smaller area or a regional road file. You can use just one sheet.

**Rebuild a sheet after changing its corners, layers or contour spacing.** Switching slots keeps each draft separate. The radio receives the last successful build of each sheet. Earlier maps that lack interval metadata keep their existing lines, with 10 m suggested for the next build.

### Map keys on the radio

| Key | Action |
| --- | --- |
| **0** | Fit Overview, or Local Detail if it is the only sheet |
| **2** | Fit the entire Local Detail sheet, including when you are outside the area |
| **1 / 3** | Zoom in / out |
| **Arrows** or **4 / 6** | Pan the map, with **4 / 6** for left and right |
| **5** | Recenter on the current GPS fix and resume following |
| **OK** | Navigate to a landmark, saved mark or heard station, save your current position, or stop navigation |

With a GPS fix inside the local area, the map opens on Local Detail. Without a fix, it fits Overview if available. Panning or pressing **0** or **2** pauses following. Press **5** to resume. During navigation, the destination, distance and bearing use the scale line.

### Map files, colors and landmarks

- **Offline sources.** Under **Map files**, supply a regional `.osm.pbf` from [Geofabrik](https://download.geofabrik.de/) or road GeoJSON. For elevation, choose the named, unzipped `.hgt` tiles from [Viewfinder Panoramas](https://www.viewfinderpanoramas.org/Coverage%20map%20viewfinderpanoramas_org3.htm). Existing contour GeoJSON keeps its original spacing. See the [corner CSV example](BLUE-ANGEL.md#corner-file-example) and [file instructions](BLUE-ANGEL.md#file-uploads-and-offline-maps).
- **Map colors.** Set colors for 12 map layers and five navigation overlays. Both sheets share the palette. The legend follows the active sheet. Write color changes without rebuilding. Day and Night monochrome modes retain their high contrast.
- **Waypoints & landmarks.** Click the preview, enter coordinates, or import CSV or GPX. Set a name, color, shape, size and label visibility. Choose **Add landmark** or **Save landmark**, then write to the radio. Both sheets share 64 programmed landmarks. The radio can store eight additional marks.
- **Backups.** A codeplug `.bin` keeps both built sheets, landmarks and colors. A `.bamap` saves one base sheet. Choose **Radio trail → Export trail GPX** after reading the radio to export your recorded route.

Automatic builds request map and elevation tiles for your selected area. The radio uses the saved maps offline. For a fully offline build, supply files for both roads and terrain or turn off the layers you do not need.

## Mini TEXT and GPS sharing

Use **Mini TEXT** on the DM-32UV and **Menu → TEXT** on a UV-5R Mini running N40. The regular **Messages** menu remains available for DMR messaging.

1. Set both radios to the same analog FM simplex frequency. Turn off scanning, dual watch and repeater offset. For the first test, use a channel without tone squelch.
2. Keep the text screen open on both radios. Choose **Write message** or a preset. Hold **OK** on a preset to edit it. Messages can contain up to 50 characters.
3. Send a short test. **Delivered** means the other radio acknowledged the message.

To share your location, wait for a GPS fix and choose **Mini TEXT → Send GPS**. Review the draft, for example `GPS 39.74051,-75.54700`. Press **OK** to send or back out to cancel. The draft expires after 60 seconds and requires a fix at send time.

**GPS texts transmit your coordinates in plain text.** Anyone monitoring the channel with a compatible receiver could read them. To save a received position, use **Maps → Waypoints & landmarks → Paste a Mini TEXT GPS message → Use coordinates** in Mini_Media.

## Program and personalize the radio

Start with **Read from Radio** or **Open File** in Mini_Media. Use **Save** to keep an edited codeplug on your computer and **Write to Radio** to apply it.

| Where | What you can change |
| --- | --- |
| **Channels** and **Zones** | Edit frequencies and analog or digital settings, assign zone members and arrange channel order. On Home, **Up** moves to the previous channel and wraps from the first to the last. **Down** moves to the next. Menu navigation stays unchanged. |
| **Settings menu** | Reorder categories, move individual settings between them and restore the default layout. |
| **Settings menu → Main menu** | Move Mini TEXT or other Tools actions onto the main menu. Choose **Main menu and Messages** for a second Mini TEXT shortcut inside Messages. |
| **Display** | Choose a color theme, Day or Night. Customize the Home accent for FM, DMR, P25, NXDN, YSF, M17 and D-STAR. |
| **Firmware media** | Personalize the startup image, startup sound, keypad sounds, text alerts and FM roger tones. |

On the radio, select **Settings → Display → Visual style → Blue Angel** to enable the Blue Angel appearance. **Search** opens Monitor Scan, **ScanQT** detects a tone on the tuned analog frequency, and **Fox Hunt** shows current and peak signal strength.

## Modes and limitations

| Feature | M12 support |
| --- | --- |
| Analog | FM voice, CTCSS/DCS, VFO and channel scanning, broadcast FM, and receive-only AM including airband |
| DMR | Digital voice, contacts, talkgroups and messaging |
| P25 | Phase 1 conventional voice and trunking |
| NXDN | Conventional NXDN48 and NXDN96 |
| YSF | C4FM voice in V/D-1, DN and VW |
| D-STAR and M17 | D-STAR DV simplex and M17 Codec 2 voice, both experimental upstream |
| Position reporting | Analog APRS, DMR GPS and optional conventional P25 reporting. P25 reporting defaults to off. See the [radio map guide](BLUE-ANGEL.md#use-the-radio-map). |
| Storage | Up to 1,024 channels, 68 zones and 1,024 editable contacts. The callsign lookup database is separate. |

Factory features and capacities differ. The factory ten-hour recorder, fall alarm and automatic NOAA weather alert have no established equivalents in M12. Mini TEXT retains 12 recent entries on the DM-32UV.

## Troubleshooting

| Symptom | First check |
| --- | --- |
| Only Overview appears | Confirm build `9869ba4d-Mini12` and press **2**. Look for **Local** beside the scale. |
| **No local map** or **No base map** | Read the radio and check the **Maps** summaries. If the slot says **No built sheet**, build or import it and write it to the radio. |
| **Outside map: 0 Fit** | Press **0** or **2** to inspect the saved area. Press **5** to follow GPS when back inside coverage. |
| **Tile error** | Reopen a saved sheet or rebuild it from the source. Check the preview, write again and wait for verification. |
| The two maps still look alike | Check each saved layer count and interval. Rebuild each changed slot. Fixed contour GeoJSON needs a replacement file to change the spacing. |
| Mini_Media cannot connect | Close other apps using the programming port, including the flasher. Open the downloaded HTML file in desktop Chrome or Edge and select the radio's port. |
| An AMBE voice mode is silent | Check the matching codec step in the flasher, then check channel mode and signaling settings. |
| Mini TEXT never shows **Delivered** | Check matching simplex settings and keep Mini TEXT open on both radios. Try a short preset. |
| The old startup photo still appears | Change the codeplug photo or choose **Restore built-in startup screen** in the Radio tab and write the codeplug. |

## Build and verification

The [source archive](DM32UV-Blue-Angel-M12-source.tar.gz) contains the prepared radio tree, Mini_Media source, tests and `BUILD.txt`. To inspect the build instructions on Linux, run the following from the download directory.

```sh
mkdir -p blue-angel-m12
tar -xzf DM32UV-Blue-Angel-M12-source.tar.gz -C blue-angel-m12
cd blue-angel-m12
cat BUILD.txt
```

The firmware build uses Python 3, GNU Make, a host C compiler and the RadioFoundry `csky-elf-` toolchain. Follow the DM-32UV command in `BUILD.txt` to produce `radio/build/dm32/rfoundry_dm32.bin`. Rebuilding Mini_Media with support for importing earlier media requires the original M1–M12 application images.

M12 passed the firmware size, task stack and flasher image checks. The build uses 900,012 of 901,120 application bytes. The smallest estimated task stack margin was 48 bytes in the UI task.

Offline browser tests wrote and read back both sheets through a simulated radio. The firmware renderer then verified different streets and contour densities at identical boundaries and zoom, direct sheet selection, GPS transitions and missing-sheet handling. Physical LCD, GPS and on-air behavior still need hardware verification, including YSF voice and P25 trunking.

## Credits and license

Blue Angel builds on [DM32-nxdn-p25](https://github.com/donttellmeimcute/DM32-nxdn-p25/tree/9869ba4dbf5add101c35e22b0d339fbf16e04f46), [RadioFoundry](https://github.com/RadioFoundry/RadioFoundry) and the UV-5R Mini N40 work. [T-REX](https://t-rex-website.onrender.com/index.html) inspired the map and display features.

Road data comes from [OpenFreeMap](https://openfreemap.org/), [OpenMapTiles](https://www.openmaptiles.org/) and [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright). Automatic contour generation uses [Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) and the [credited elevation sources](https://github.com/tilezen/joerd/blob/master/docs/attribution.md).

The Blue Angel integration uses [GPL-3.0-or-later](LICENSE). Bundled components retain their own licenses. See `radio/LICENSE`, `radio/AUTHORS` and `radio/LICENSES/` in the source archive.
