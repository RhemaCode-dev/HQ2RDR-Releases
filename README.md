# RDR - Radio Digital Resources

<img src="assets/rdr-logo.png" alt="RDR - Radio Digital Resources" width="240" />

**Current stable version:** `2.12.0`

Existing installer filenames and data locations remain compatible with previous versions.

RDR is a desktop ham radio logger for everyday operating, DXing, activations, nets, contest-style sessions, QSL workflows, and station management. It brings logging, CAT control, QRZ, LoTW, DX Cluster, POTA/SOTA activations, maps, audio recording, statistics, and QSL card generation into one dark-themed app.

Developed by **RhemaCode**.

- Official website: https://rhemacode.com
- Support: roberto@rhemacode.com

## Download

Download the latest builds from the [Releases page](https://github.com/RhemaCode-dev/HQ2RDR-Releases/releases).

Stable `2.12.0` is published for Windows and Linux:

- [Windows Installer](https://github.com/RhemaCode-dev/HQ2RDR-Releases/releases/download/v2.12.0/HQ2RDR_Setup_v2.12.0.exe)
- [Linux x64 Portable ZIP](https://github.com/RhemaCode-dev/HQ2RDR-Releases/releases/download/v2.12.0/HQ2RDR_Linux_x64_v2.12.0.zip)

The app also includes a channel-aware updater. Use `Settings` to choose the stable or beta update channel.

## Screenshots

Current screenshots are maintained on the [official RDR product page](https://rhemacode.com/es/hq2rdr-logger).

### Logbook, Band Map and DX Cluster

![RDR logbook with Band Map and DX Cluster](https://rhemacode.com/hq2rdr/avalonia-logger.png)

### 3D globe, activations and QSL/Sync services

![RDR 3D globe with activations and QSL/Sync services](https://rhemacode.com/hq2rdr/avalonia-globe.png)

### Station assistant

![RDR station assistant beside the logbook and Band Map](https://rhemacode.com/hq2rdr/avalonia-assistant.png)

## Main Features

- **Fast QSO capture:** callsign, RST, comments, name, QTH, country, power, grid, duplicate checks, and previous-contact context.
- **Multiple logbooks:** create, switch, filter, edit, import/export ADIF, and keep different operating activities separated.
- **Station Control:** CAT, frequency, mode, power, VFO, station radio, station antenna, and band quick-selects in a dedicated dock.
- **CAT integration:** FLRig and rigctld-compatible workflows for reading and sending radio state.
- **Digital auto-log:** WSJT-X, JTDX and MSHV UDP/ADIF broadcasts.
- **QRZ.com:** callsign lookup, profile data, photos, cache, embedded QRZ tab, logbook uploads, and confirmation workflows.
- **LoTW:** TrustedQSL-assisted uploads and confirmation matching where configured.
- **DX Cluster:** configurable cluster hosts, filters, color-coded spots, reconnect handling, and spot preparation from selected logbook QSOs through the context menu.
- **POTA/SOTA activations:** live activation tables, fixed park workflows, hunter references, park lookup, and distance context.
- **QSL Designer:** custom card templates, boxed field positioning, preview, batch JPG output, and email delivery.
- **Maps and globe:** 2D DX Map and 3D DX Globe with paths, filters, distance context, and gray-zone support.
- **Audio:** QSO recording, MIC/RX/PLAY meters, and recording feedback in the logger.
- **Statistics:** DXCC, WAS, WAC, bands, modes, dates, confirmations, equipment, power, and distance summaries.
- **Weather and propagation:** UTC clock, weather from grid, HamQSL propagation, SFI, K-index, and status-bar indicators.
- **Cloud sync:** optional paid multi-device sync with license activation and retry handling.
- **Bilingual UI:** English and Spanish interface plus bundled user guides.

## What's New In 2.12.0

- **Remote antenna switch:** an ESP32 drives the station's AT-16 antenna switch through the station bridge. Station Control has a row of antenna buttons with `Ground all`, nothing switches while the radio transmits, and each VFO and band brings back its antenna. Every antenna is grounded when the power supply goes off, and when the bridge starts with it off, and the bridge reaches the switch over USB if its Wi-Fi fails.
- **DX Cluster and Activations:** about four times as many spots in view in one compact list, and a Bands view with one column per band. Cluster spots show the right country and whether it is a new DXCC or a new band, and Activations refreshes by itself while it is on screen.
- **Band Map with the FT-710 scope:** the radio's waterfall and spectrum trace behind the Band Map's spots, with Follow scope, span buttons and click-to-tune.
- **Workspace:** an application menu bar (File, View, Radio, Window), every screen a tab that closes and comes back from View, Settings in its own window, layouts in the Window menu with each window's position and monitor, floating windows that work, and five screens on a new install.
- **Remote audio:** an RX buffer that grows after a Wi-Fi stall and shows its cuts, RX audio sent evenly every 20 ms, faster PTT and TX audio, a microphone pre-roll for the radio's own PTT, the Audio TX/RX panel, and the VST3 chain on Linux.
- **FT8 and VFOs:** Decode tunes the radio to the band's FT8 frequency and puts its mode back afterwards, FT8 TX keeps in step with the period, and both FT-710 VFOs work over rigctld, also from RDR Mobile.
- **QSL and contests:** eQSL upload and confirmations, one QSL column for QRZ, LoTW and Club Log, and the ARRL 10-Meter Contest with its estimated score.
- **Spectrum:** an averaged trace that shows weak signals, and a waterfall that moves smoothly on macOS.

## What's New In 2.11.0

- **FT8 from the remote station:** the station bridge decodes and transmits FT8 from the FT-710's USB audio. The new FT8 tab shows each period's decodes with country and distance, a QSO card, a queue of stations calling you and a decoder waterfall.
- **Microphone processing for the remote station:** an EQ curve with a preview panel that never transmits, a compressor with presets or custom settings, and on Windows RNNoise noise reduction and a chain of VST3 plug-ins.
- **Waterfall:** automatic Floor and Ceiling from the band's own levels, and a Contrast control from 1 to 10 for how dark the noise draws.
- **Station Control:** meters that respond at once, an ALC meter and a high SWR alarm, the radio's current and voltage while transmitting, station power in the REMOTE strip, and one Connect for the bridge and CAT.
- **Activations:** MORE in QSO Entry takes POTA, SOTA, WWFF, BOTA, IOTA and other references, and picks the program from the reference's format.
- **Recording:** QSO recordings can take the radio side from the remote station's audio.

## What's New In 2.10.0

- **Remote station power supply:** with a Tasmota plug on the radio's power supply, Station Control's `Station` section shows `Supply` and switches it. Switching off takes a second click, switches the FT-710 off over CAT first and is refused while the radio transmits; switching on gives the radio power and switches it on.
- **Microphone with the radio's own PTT:** a foot switch plugged into the FT-710 at the remote station can key it with the computer's microphone, after turning on `Settings > Remote Station > Send microphone when the radio's own PTT keys it`.
- **QRZ nickname:** QRZ.com lookups show the operator's nickname, as in `Todd "Mic" Burnette`.
- **Remote station:** a guided installer sets up a new FT-710 remote station on Debian, and the station bridge serves RDR Mobile. With the supply off, the bridge leaves rigctld alone, the radio comes back in about 15 s instead of 74 s, and a rigctld that stops answering is restarted.
- **Station Control:** scrolling the panel with the mouse wheel or trackpad no longer tunes the radio when the frequency passes under the pointer.

## What's New In 2.9.0

- **A calmer, clearer look:** RDR uses the cyan from its logo as its one accent instead of the system blue and assorted greens, and color now means something: a state (pending, confirmed, warning, error) or a band. Headings and labels are neutral, figures and frequencies are monospaced, and the app stays dark when the system is in light mode.
- **Top bar and QSO Entry:** the top bar shows the clock, CAT, operator, UDP, weather and propagation as plain text and only turns yellow or red when something needs attention. QSO Entry has one label style, a larger monospaced call field, and Save and Clear respond to a click anywhere on the button.
- **Logbook:** denser rows fit about a third more QSOs on screen. Distances read `9,546 km` and turn amber for DX, frequencies keep three decimals with a small band-color mark, and Logbook, Cluster, Activations, Audio and Macro Pad share one pager.
- **Stats:** Operating opens with four compact figures and QSOs by hour as the main chart, with the current UTC hour highlighted. Bands, distances and QSL status are thin bars or short lists.
- **Station Control:** switch the FT-710 on and off from the `Station` section when it is on rigctld, also through the remote station. Sections can be moved and hidden per layout with `Customize`. Band buttons, sliders and section headers are quieter, and the panel no longer repeats its own title.
- **Nets and empty screens:** net days follow the app language and long notes stay on one line. An empty Macro Pad, AI assistant, spectrum or Audio Controls panel says what is missing and offers the one action that fixes it.
- **Fixes:** dates read the same everywhere (`2026-11-14 06:52 UTC`) and counts use real plurals; the DX Map legend is no longer hidden under the zoom buttons; Band Map labels are no longer crossed by the scale; tool tabs wrap instead of being cut off; the QSO summary title follows the app language; the remote station PTT watchdog keeps running after hours with the radio off; and the setup assistant explains rigctld radios correctly.

## What's New In 2.8.0

- **FT-710 Station Control:** the radio's CAT controls sit in sections that open and close, show a summary of their state when closed and remember how you left them in each layout. Receive has the preamp (IPO, AMP1, AMP2), ATT, RF gain and AGC. Filters has NR, NB, DNF, notch, contour, IF shift and RX width. Operation has split, A=B, A/B swap and the clarifier. TX audio has the TX bandwidth, MOD source, speech processor, mic EQ and monitor. CW, shown in CW modes, has the keyer speed, pitch, break-in and the keyer memories. FM, shown in FM, has the squelch. Station reads the radio clock and sets it to the computer's UTC time. The band buttons recall the radio's own band stack.
- **FT-710 spectrum:** the Spectrum panel sets the radio's scope level, which also sets the waterfall brightness, and its speed, and switches the scope to CENTER when it is in CURSOR or FIX.
- **rigctld:** Hamlib rigctld is a supported CAT backend next to FLRig, including the FT-710 advanced controls. RDR waits longer between polls while the radio does not answer, and does not key PTT on a radio that is not answering.
- **Remote station:** with an FT-710 on a remote host running the RDR station bridge, RDR plays the receive audio, sends the transmit audio, keys PTT with a watchdog on the remote side, shows the remote spectrum and waterfall, plays voice macros through the remote transmitter and sets the remote audio levels.
- **Club Log:** uploads use the Club Log REST API with a personal token, and the logbook has a Club Log status column and a pending filter.
- **Audio:** QSO recording, playback and voice macros work on Linux, Settings > Audio shows the level meters, and macro shortcuts are captured by pressing the keys.
- **Logging:** QSOs show USB or LSB instead of SSB and export ADIF `MODE=SSB` with `SUBMODE`, the operator's POTA park is exported as `MY_POTA_REF`, contest points use the station's own country, spots on another band get the right sideband, and QSO Entry reflows in narrow panels.
- **Fixes:** startup no longer fails after an upgrade that adds logbook columns, a duplicate LoTW certificate import no longer waits 60 seconds, and the QSL Queue counter is right after switching logbooks.

## What's New In 2.7.0

- **Setup assistant:** a guided first-run setup covers operator and station, operating profile and first logbook, QRZ.com with connection tests, LoTW with TrustedQSL, certificate guidance, a web account check, a per-logbook station location and a signing test that uploads nothing, CAT radio detection with a read-only test, antennas, audio with a level meter, DX Cluster, digital auto-log for WSJT-X, JTDX and MSHV, and QSL email with provider presets. A setup summary page and contextual links point to anything still missing.
- **Settings:** Settings has its own view with sidebar navigation, task-based sections, search, a single save model with an unsaved-changes bar, and QRZ and LoTW pages with per-logbook tables. New installations no longer ship operator defaults and ask for a callsign, and new logbooks no longer contain sample QSOs.
- **FT-710 and spectrum:** USB spectrum with a stationary waterfall, display controls, active-VFO tuning, a callsign strip, layout preferences, antenna tuner controls, a responsive band strip, compact rig controls and radio CAT compatibility shown during setup.
- **Logging:** compact QSO history across logbooks, configurable Save and Clear shortcuts, a single DUPE warning, contest ADIF imports into General with logbook-scoped duplicate checks, corrected Cabrillo station identity and complete CQ WW headers, a QSO summary that uses the available space and a QSO Entry row that resizes when docked beside another panel.
- **Nets:** an RDR operator layout and a mixed callsign queue.
- **Maps:** the DX Map basemap works offline without a CARTO API key.
- **Audio:** voice macros can play with or without automatic PTT.
- **Branding:** the approved RDR app icon.

## What's New In 2.6.0

- CQ WW SSB scoring adds per-band totals, zone/country multipliers, contest-specific duplicate checks, multiplier hints in Cluster/Band Map, last-QSO score gains and received-zone entry focus.
- Cloud Sync preserves logbook type and every contest setting across devices, including empty logbooks and configuration edits without new QSOs. Apply `supabase_logbook_contest_safe.sql` before using metadata sync, then first sync the device holding the complete contest configuration.
- Logging adds ADIF import confirmation, preserves digital submodes, receives digital auto-log UDP broadcasts and optionally filters worked stations while entering a callsign.
- Station Control improves radio selection, meter stability, peak display, FT-710 TX bandwidth controls and CAT diagnostics. DX Cluster connects automatically at startup.
- Band Map improves station/frequency alignment, source grouping, scroll behavior and tuning from the frequency axis. Maps/Globe add solar gray line, corrected band/mode filters and collapsible filter panels.
- QRZ receives compact browser navigation, search, zoom, QSO follow/pin controls and a collapsible contact summary. LoTW preserves confirmations, and Club Log adds ADIF batch uploads.
- Audio supports RX audio in stereo QSO recordings. Net control adds a floating operator view and Excel/PDF exports. The app now uses the RDR name while retaining compatible data directories and installer filenames.

## What's New In 2.5.0

- **Net control and reports:** regional net-control sessions, reports, personal participation reports, report-editor layout improvements, and bundled Latin American schedules.
- **Voice macros and PTT:** PTT macro transmission, per-macro shortcuts, and Learn for the Avalonia PTT shortcut.
- **Cluster workflow:** follow the active radio band and prepare spots from selected logbook QSOs through the context menu.
- **LoTW recovery:** full confirmation resync and incremental watermarks.
- **CAT and FT-710:** configurable CAT polling, FT-710 bandwidth priority/read validation, and SSB MOD SOURCE control.
- **WAE QTC:** WAE DX SSB QTC support.
- **Maps, Activations, and docking:** reduced globe date crowding, clarified active-contact routes, compact filters, and cursor-anchored drag previews.
- **Logging reports:** portable callsign operating-country recognition and over-S9 sent/received signal levels.
- **Station assistant:** Ollama and Gemini providers, bounded logbook search, and conditional provider/model settings.
- **QSO entry:** compact responsive QSO Entry and MORE panels with distinct POTA sections.
- **Desktop cleanup:** removal of the retired legacy Python desktop application.

## What's New In 2.4.0

- Saved audio now has playback, stop, filtering, pagination, and direct navigation to linked QSOs.
- CQ voice macros can be recorded, created, edited, re-recorded, deleted, colored, and opened with a keyboard shortcut.
- The colored Macro Pad can be docked or floated and keeps symmetric full-card buttons in a responsive grid.
- Audio-device routing lives in Settings while the Audio workspace focuses on recording, macros, and saved audio.
- MIC, RX, and PLAY meters use a more useful signal scale.
- DX Cluster spots use proportional columns in wide docks and complete compact cards in narrow docks.
- The QRZ workspace is cleaner and VFO wheel tuning follows the digit beneath the pointer.

## What's New In 2.3.0

- DX Cluster host and filter controls now fit narrow docks while leaving more vertical room for spots.
- DX Globe filters and actions stay usable without horizontal overflow in compact workspaces.
- The UTC hourly activity chart uses a responsive full-width row so hours 00 through 23 remain visible.
- USB and LSB Cluster comments normalize to SSB, with conservative SSB inference for clear HF phone segments.
- `Their Power` accepts arbitrary reported values in addition to the existing presets.
- Cluster rows matching the active VFO are highlighted within a 100 Hz tolerance.
- Installed and portable packages include the integrated English and Spanish help guides.

## What's New In 2.2.1

- Saved workspace layouts are protected from stale settings snapshots held by Audio, QSL Designer, Cloud Sync, the main window, or another application process.
- Each layout save updates only its selected profile while preserving every other layout from the latest configuration on disk.
- Simultaneous settings writers are coordinated across application processes.
- Configuration replacement is atomic and the previous valid file is retained as `config.json.bak`.
- An intentional reset clears only the selected layout profile.

## What's New In 1.6.4

- QSL Designer layouts now use percentage-based coordinates so fields scale across template resolutions.
- Field placement uses draggable boxes with centered text and grouped font sizing for a more consistent card look.
- Generated QSL cards now use compact JPG output with proportional resizing for email-friendly attachments.
- Logbook row context menus can generate, send, or generate-and-send QSL cards for a row or current selection.
- QSL email attachments now use the correct MIME type for generated JPG files.

## What's New In 1.6.3

- Updated About, installer metadata, cloud license messages, sync validation messages, and support links to use RhemaCode branding.
- Replaced old personal email references with `contacto@rhemacode.com`.
- Added official bilingual product links for English and Spanish users.
- Refreshed English and Spanish user guides for the current 1.6.x interface and workflows.

## What's New In 1.6.2

- Refined the QSO capture form into a faster operating flow: callsign, RST/S, RST/R, comments, then name, QTH, country, correspondent power, and grid.
- Removed duplicate radio and antenna controls from the QSO MORE panel; station radio and antenna now remain in the Station Control dock.
- Reduced MORE to advanced contest, activation, park, QRZ, and previous-contact context.
- Added a previous-contact summary with previous QSO count, last QSO, worked bands, modes, and last saved note when available.
- Compacted POTA fixed/hunting park cards and QRZ context so more workspace remains visible while MORE is open.
- Aligned callsign, RST, and comments fields vertically for cleaner live operation.
- Updated this release repository documentation with screenshots and feature summaries.

## Stable Changelog

### 2.12.0, 2026-12-26

- Added remote control of the station's antenna switch: ESP32 firmware, the station bridge, and antenna buttons in Station Control.
- Added a Bands view and a compact list to DX Cluster and Activations; Activations now refreshes by itself.
- Added automatic grounding of the station's antennas when its power supply is off, and a USB fallback for the antenna switch.
- Added the FT-710 waterfall and spectrum trace to the Band Map, and both FT-710 VFOs over rigctld.
- Added the application menu bar, Settings in its own window, working floating windows and window positions per monitor; every screen is now a tab.
- Added eQSL, the ARRL 10-Meter Contest with its estimated score, the Audio TX/RX panel, the averaged spectrum trace and VST3 plug-ins on Linux.
- Improved remote audio: an RX buffer that rides out Wi-Fi stalls, evenly paced RX packets, faster PTT and TX audio, and a pre-roll for the radio's own PTT.
- Fixed cluster spots without a country or with the wrong one, and what counts as a new DXCC or a new band.
- Fixed RDR Mobile audio after the bridge rebuild, mode changes on the FT-710's VFO-B, FT8 TX timing, and the waterfall's pace on macOS.

### 2.11.0, 2026-12-05

- Added FT8 decoding and transmission at the remote station, and the FT8 tab in RDR.
- Added microphone processing for the remote station: EQ, compressor, and on Windows noise reduction and VST3 plug-ins.
- Added automatic Floor and Ceiling and a Contrast control for the waterfall, the ALC meter and high SWR alarm, TX current and station power in the REMOTE strip.
- Added activation references for any program in QSO Entry, and QSO recording from the remote station's audio.
- Fixed the QSO Entry split, slow Station Control meters, a slow radio power-on in RDR desktop and Tune from RDR Mobile.

### 2.10.0, 2026-11-22

- Added switching the remote station's power supply from Station Control through a Tasmota plug.
- Added sending the microphone while a foot switch on the FT-710 keys the remote radio, and the QRZ nickname in looked-up names.
- Added the guided remote station installer and RDR Mobile support in the station bridge.
- Fixed a slow radio power-on after the supply comes back, and a rigctld that stopped answering while the radio had no power.

### 2.9.0, 2026-11-17

- Changed the whole interface to one accent color, neutral headings and labels, monospaced figures and color only for states and bands.
- Changed the top bar, QSO Entry, the logbook table, Stats, Station Control and Nets to a quieter, denser layout, with one shared pager and designed empty screens.
- Added switching the FT-710 on and off from Station Control on rigctld, and moving and hiding Station Control sections per layout.
- Fixed date and count formats, the DX Map legend, Band Map labels, cut-off tool tabs, the QSO summary title language, the remote PTT watchdog after hours with the radio off, and the setup assistant texts for rigctld radios.

### 2.8.0, 2026-11-15

- Added FT-710 Station Control sections with preamp, ATT, RF gain, AGC, split, clarifier, DNF, monitor, squelch, CW keyer and memories, the radio clock and the band stack on the band buttons.
- Added FT-710 scope level, speed and CENTER controls, and the FT-710 mic EQ and speech processor.
- Added rigctld as a supported CAT backend, the remote station through the RDR station bridge, and Club Log uploads with the REST API.
- Changed SSB QSOs to show USB or LSB and export ADIF `MODE=SSB` with `SUBMODE`.
- Fixed the POTA park in ADIF, contest points outside Honduras, sidebands for spots on another band, startup after schema upgrades, duplicate LoTW certificate imports and the QSL Queue counter.

### 2.7.0, 2026-11-02

- Added the guided setup assistant, setup summary page and contextual setup links.
- Rebuilt Settings with sidebar navigation, task-based sections, search, an unsaved-changes bar and per-logbook QRZ and LoTW pages; removed operator defaults and sample QSOs from new installations.
- Added per-logbook TrustedQSL station locations with a signing test, and the cluster connect-on-startup option.
- Added FT-710 USB spectrum, waterfall, display, VFO tuning and antenna tuner controls, a responsive band strip and CAT compatibility hints.
- Added compact cross-logbook QSO history, configurable Save/Clear shortcuts, net operator layout and mixed queue, offline DX Map basemap and optional automatic PTT for voice macros.
- Fixed contest ADIF import duplicates, Cabrillo headers, duplicate DUPE warnings and docked QSO Entry/summary sizing.

### 2.6.0, 2026-10-25

- Added CQ WW SSB totals, per-band multipliers, contest duplicate rules, spot multiplier hints, last-QSO score gains and received-zone entry focus.
- Added cross-device logbook type and contest configuration sync, including empty logbooks and settings-only edits.
- Improved ADIF/digital logging, CAT controls and diagnostics, automatic Cluster connection, Band Map tuning, gray line and map filters.
- Added the compact QRZ browser workspace, preserved LoTW confirmations, Club Log ADIF uploads, RX audio recording and expanded net-control views/exports.
- Updated the app branding to RDR while preserving compatible data locations and installer filenames.

### 2.5.0 — 2026-09-29

- Added regional net-control, report, participation, and bundled schedule workflows.
- Added PTT voice macros, per-macro shortcuts, the Avalonia PTT shortcut, active-band cluster follow, selected-QSO spot preparation, LoTW resync, configurable CAT polling, FT-710 controls, and WAE DX SSB QTC support.
- Added globe date-layout, map-route, and compact-filter improvements, over-S9 signal reports, and portable callsign country recognition.
- Added Ollama/Gemini station assistance, bounded logbook search, conditional provider settings, and compact POTA-oriented QSO Entry/MORE panels.
- Anchored docking previews to the cursor and removed the retired legacy Python desktop application.

### 2.4.0 — 2026-08-12

- Made saved recordings actionable and added a complete CQ voice macro workflow.
- Added a dockable, colored, responsive Macro Pad and improved audio meter scaling.
- Moved persistent audio-device routing into Settings and stabilized Audio control interaction.
- Added responsive wide and compact DX Cluster spot layouts.
- Simplified the QRZ workspace and corrected VFO digit wheel targeting.

### 2.3.0 — 2026-08-01

- Compacted DX Cluster and DX Globe controls for narrow dock layouts.
- Made the UTC hourly activity chart responsive and fully visible.
- Improved SSB mode normalization and conservative phone-segment inference.
- Added arbitrary correspondent power entry and active-VFO Cluster spot highlighting.
- Restored the integrated English and Spanish help guides in packaged builds.

### 2.2.1 — 2026-07-23

- Protected saved workspace layouts from stale or concurrent settings writers.
- Added profile-level layout merging and isolated intentional reset behavior.
- Added atomic configuration replacement and `config.json.bak` recovery.

### 2.2.0 — 2026-07-23

- Route/date-aware HF solar geometry and independent antenna suitability guidance.
- Actionable duplicate-QSO review with stored unique-ID format labels.
- Confirmed single-copy deletion through the existing Cloud Sync queue.
- Time-aware duplicate matching that preserves legitimate repeat contacts.

### 2.1.0 — 2026-07-17

- Interactive route-based HF propagation prediction and 24-hour band guidance.
- Linux x64 portable release packaging and update metadata.
- Native .NET Net Manager workflows.
- True desktop UI scaling and compact-screen improvements.
- Expanded DX Map, DX Globe, Station Control, and contest-entry workflows.

### 1.6.4 — 2026-05-26

- Resolution-independent QSL Designer layouts with boxed field editing.
- Uniform grouped QSL font sizing and centered text rendering.
- Compact JPG QSL output with proportional resizing for smaller email attachments.
- Logbook context actions for generating and sending QSL cards.
- Correct MIME metadata for JPG QSL email attachments.

### 1.6.3 — 2026-05-22

- RhemaCode branding and support contact updates.
- Official English and Spanish product page links.
- Refreshed user guides for the 1.6.x workbench and logging workflow.
- Release documentation points users to RhemaCode support and product pages.

### 1.6.2 — 2026-05-22

- New compact QSO capture layout.
- New previous-contact summary in MORE.
- More focused, shorter MORE panel for contest, activation, park, QRZ, and history context.
- Improved visual alignment of callsign, RST, and comments fields.
- Public release README and screenshots are now generated from versioned documentation.

### 1.6.1 — 2026-05-21

- Rebuilt DX Map as a live Leaflet view without periodic full-page reloads.
- Added DX Map filters for band, mode, and date/time.
- Improved DX Map hover details with callsign, band, mode, date/time, grid, location, comment, and distance.
- Fixed gray-zone rendering and short-path drawing across wrapped map views.
- Added MIC, RX, and PLAY audio meters in the Audio tab and QSO action bar.
- Added configurable columns for logbook and DX Cluster tables.
- Improved activation and cluster table usability.

### 1.6.0 — 2026-05-21

- Introduced the stable 1.6 workbench with fixed QSO entry and integrated workspace tabs.
- Added the Station Control dock for CAT, radio, antenna, rig status, and quick band controls.
- Expanded audio recording workflows.
- Improved POTA/SOTA live activation views.
- Added integrated bilingual help.
- Promoted recent beta stability and layout improvements into the stable channel.

## Installation Notes

### Windows

Download and run `HQ2RDR_Setup_v2.12.0.exe`. The installer upgrades an existing HQ2RDR installation while preserving its application identity and `%APPDATA%\HQ2RDR` user data.

### Linux

Download `HQ2RDR_Linux_x64_v2.12.0.zip`, extract it, make the `HQ2RDR` binary executable if needed, and run it. The package is self-contained for Linux x64; embedded web views may still require distribution-provided GTK/WebKit components.

### Remote station

RDR desktop and RDR Mobile can operate a Yaesu FT-710 at a remote station over Tailscale. The station runs on a Debian 12 or 13 computer next to the radio, and its guided installer is published on its own as **RDR Station** on the [Releases page](https://github.com/RhemaCode-dev/HQ2RDR-Releases/releases) (`rdr-station-<version>.tar.gz`, with its `.sha256`). Unpack it on the station and run `sudo ./install.sh`; running a newer package's installer the same way updates the station and keeps its token and settings. The `README.md` inside covers installing, updating, and the optional power supply plug and antenna switch.

### Supported desktop platforms

The supported desktop distributions are the Windows installer and Linux x64
portable ZIP listed above. Both are built from the .NET/Avalonia desktop
project.

### Cloud contest settings after upgrading to 2.6.0

For independent cloud deployments, the administrator must apply
`supabase_logbook_contest_safe.sql` before synchronizing logbook contest settings.
Update both devices, sync the device holding the complete contest configuration
first, then sync the other device. Verify the logbook type, contest, sent exchange,
category, operator class, power class, assisted setting and overlay.

## First Run Checklist

On first run, the setup assistant walks through these steps. You can reopen it at any time from `Settings` > `Setup assistant`.

1. Open `Settings`.
2. Set your operator callsign and grid.
3. Configure QRZ credentials if you use QRZ lookup or uploads.
4. Configure LoTW/TrustedQSL if you upload to LoTW.
5. Add station radios and antennas.
6. Configure CAT if you want rig frequency/mode integration.
7. Choose your update channel: stable or beta.

## Support And Diagnostics

- Use the built-in `App Log` tab for diagnostic messages.
- Use the integrated help guide from the `?` button.
- For release downloads, use this repository's [Releases page](https://github.com/RhemaCode-dev/HQ2RDR-Releases/releases).
- Official website: https://rhemacode.com
- Support: roberto@rhemacode.com
