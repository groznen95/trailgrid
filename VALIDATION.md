# Kadir's Map validation

## 0.1.27

Built with the launcher's `native-build` against Horizon Nightly 2026-12-13 (`7ec3f5b`), Minecraft 26.3 and Mixins `e59da90`, on macOS Apple Silicon. `cargo horizon-mod check` passes. The radar shows nothing on remote servers: it works only in singleplayer and for the host of an opened LAN world, so it cannot reveal entities behind blocks where a server has not allowed it. `Game::hud` is test-only in `7ec3f5b`, so the map-only frame builds its HUD batch with `HudBatch::new` and `hud_into`. Not yet run in game.

## 0.1.26

- Horizon Nightly 2026-11-22 (`f1bb66f`) selected `native-f1bb66f-0d36ac8103f5` in the test profile. All 66 archive entries matched the source files.
- The serial Rust suite passed 149 tests, with three optional benchmarks ignored. A separate test of the map layout checked seven widths from 320 to 2560 pixels for local and multiplayer controls, with both sidebar types open and with the sidebar closed.
- The updated map opened in the local test world. Horizon reported an occluded window when asked to capture the frame. Visual review of the updated controls is pending.
- The main Horizon profile selected `native-f1bb66f-73e56e0e97e9`. The installed archive matched the release package. Freecam+ and all ten existing map data files retained their SHA-256 hashes.

## 0.1.25

- Horizon Nightly 2026-11-22 (`f1bb66f`) selected `native-f1bb66f-0c0c1c3f9dd9` in the test profile. The archive passed its integrity check and the serial Rust suite passed 149 tests, with three optional benchmarks ignored.
- In `Kadir-025-QA`, right-clicking Last Death enabled tracking. Turning 180 degrees reversed the arrow while the distance and elevation stayed at 24 m and +5. A second right-click hid the arrow. Reaching the marked position showed the arrival message and then cleared it.
- The recent death marker offered Replay item scatter. Selecting it after the initial effect had ended displayed the dropped diamond and apple icons again. The replay cleared after its animation.
- The main Horizon profile selected `native-f1bb66f-c49f47a79aaf` with Freecam+. The installed map archive matched the release package, and all ten existing map data files and the Freecam+ package retained their SHA-256 hashes.

## 0.1.24

- Horizon Nightly 2026-11-22 (`f1bb66f`) built and selected `native-f1bb66f-7aaf7ad15ed8` in the test profile. All 66 packaged files matched the source tree.
- The serial Rust suite passed 148 tests with three optional benchmarks ignored. The new test covers both red phases, the expiration time and reduced motion.
- In the isolated `Kadir-024-QA` world, the in-world and minimap death markers alternated between the two red colors. The world map showed the red skull with the dropped diamond and apple icons at close zoom. The icons disappeared after the effect expired.

## 0.1.23

- Horizon Nightly 2026-11-22 (`f1bb66f`) built and selected `native-f1bb66f-1010ed36b701` in the test profile. The 0.1.23 source package matched all 66 packaged files and its SHA-256 checksum.
- A local smoke test opened the saved waypoint at X -72, Z -80 with native block models while the player was at X 1200, Z 0. The final build stayed in Saved 3D while rotating with the chunk grid enabled. A screenshot showed the projected grid following the slope.
- The serial Rust suite passed 147 tests, with three optional benchmarks ignored. One parallel run failed two existing asynchronous atlas-identity assertions while Horizon was active. The new tests cover near-plane clipping, relief projection and retention of foreign claims in a later survey.
- The claim layer changes were tested against fixtures. A live Horizon SMP claim survey was outside this check.

## 0.1.22

- Horizon Nightly 2026-11-22 (`f1bb66f`) built and selected `native-f1bb66f-d1a26e84131f` in the test profile.
- The Rust suite passed 146 tests, with three optional benchmarks skipped. The orbit coverage test verifies chunk selection before and after rotation across negative coordinates.
- In the local test world, the cube opened Horizon's world renderer with visible block geometry. Rotating a wide view retained native 3D. Zooming past the loaded area showed the 2D status, and zooming in restored native 3D.
- The main Horizon profile updated from 0.1.17 and selected `native-f1bb66f-b4696acc6bbb` with Freecam+ 2.0.5. The Freecam+ package and all seven map data files matched their SHA-256 hashes from before the update.

## 0.1.21

- The Horizon Nightly 2026-11-22 SDK (`f1bb66f`) built and selected `native-f1bb66f-47b0242b42d9` in the test profile.
- The Rust suite passed 145 tests. Three optional benchmarks were ignored. The new PNG test checks block boundaries, negative chunk coordinates, transparent gaps, and single-image export when region splitting is enabled.

- In the isolated `Kadir-021-QA` creative world, the two-corner export wrote a PNG, the 2D exploration overlay tinted uncovered space, and the save scan showed its progress and reported 204 imported chunks. Xaero's review dialog opened with its source profile and Apply and Cancel controls. The waypoint sidebar opened and selecting the test marker moved the view and displayed its ring.

## 0.1.18

- The signed SDK for Horizon Nightly 2026-11-22 (`f1bb66f`) built the mod. The native package checker passed.
- The standalone Rust suite passed 144 tests. Three optional benchmarks were ignored. The new regression test checked lookahead reads across negative coordinates and confirmed that the nearby cache stays separate from distant terrain.
- The offscreen comparison used the same world seed, starting position, 1920 × 1080 resolution and a separate 761 MB cache copy for each version. Across the three movement intervals, the median interval p95 for CPU map drawing went from 3.676 ms to 2.975 ms. The highest interval p95 went from 4.747 ms to 3.962 ms.
- A local-world smoke test covered rotation, pitch, the right-click menu, returning to 2D and keeping a waypoint. On Horizon SMP the surface map and waypoint list opened successfully, and the main profile's map data hashes stayed the same. The foreign-claim switch persisted, but the test view did not provide a measurable foreign overlay.

## 0.1.16

The checked source package built with Freecam+ on Horizon Nightly 2026-11-22 (`f1bb66f`). In a disposable world with sandstone, brick, and plank surfaces, close zoom displayed texture details inside individual blocks and the 3D panel showed the structures at different elevations. Both settings changed what the screen displayed, and the existing waypoint still opened the correct area.

After restarting the client with the player more than 600 blocks away, opening the same waypoint displayed the stone tower in the 3D panel from cached heights. Horizon SMP opened the map and waypoint list with a copy of the existing cache. The original map files matched their pre-test hashes.

## 0.1.15

Horizon Nightly 2026-11-22 (`f1bb66f`, 21:01 UTC) built Kadir's Map and Freecam+ together. The radar calls the Nightly's mob layer renderer with the engine's resolved armor layers.

The test build opened a copy of `New World` with the map enabled and passed the Freecam movement check. On Horizon SMP, the waypoint list opened and the claims toggle displayed and hid a nearby claim. The live test retained the existing cache paths and waypoint records in the copy, and the original map data matched its pre-test hashes.

## 0.1.14

The source package passed the native package checker and built alongside Freecam+ on Horizon Nightly 2026-11-22 (`2b77287`). On the pinned SDK, 142 tests passed and three were ignored. The claim tests cover a successful claim and unclaim, a rejected request, and a complete 11 × 11 survey at negative coordinates.

On live Horizon SMP, the toolbar switch showed an amber overlay for a nearby claim and hid it on a second click. Automatic survey lines stayed out of chat. The client opened the map and waypoint list with a copy of the existing cache, and the source map data retained its hashes. The live check only read claim data.

## 0.1.13

The source `.hmod` passed the native package checker and built on macOS Apple Silicon for Horizon Nightly 2026-11-22 (`2b77287`), Minecraft 26.3 and Mixins `e59da90`.

In a local world, Ctrl+F found a setting from a different tab by its English and Russian names. The setting could be changed from the results. At GUI scale 2, the waypoint Share menu opened a link in the chat input, and Escape closed the menu before closing the waypoint list. The first Delete click kept the waypoint and asked for confirmation.

On Horizon SMP, the world map and waypoint list opened with a copy of the existing profile. The copy retained the original waypoint records and cache paths. All map files in the original profile kept their SHA-256 hashes during the check.

## 0.1.12

The native package passed the registry checker and built as `native-2b77287-29b6adc81ee6` on Minecraft 26.3 and Horizon Nightly 2026-11-22. The test instance uses the same package as the prepared download.

The redesigned screens were exercised at 960 × 640 GUI units in English and 480 × 320 in Russian. The in-game checks covered waypoint search and selection, the map sidebar and context menu, PNG export, changing and dragging settings, radar categories, minimap placement, and returning from the cache screen. The first click on a waypoint's delete button left the saved waypoint in place and exposed confirmation.

On Horizon SMP, the final build opened the map and waypoint list on a copy of the existing profile. All prior waypoint records and cache paths were present. The main profile's map files kept their pre-test hashes.

## 0.1.11

The package passed the registry checker and built as `native-2b77287-6bc316a5b65f` on macOS Apple Silicon against Horizon Nightly 2026-11-22 (`2b77287`), Minecraft 26.3 and Mixins `e59da90`. On the exact SDK, 140 tests passed and three were ignored.

In a disposable save, typing replaced the default waypoint name, Tab switched between the name and group fields, and F2 changed the selected waypoint without losing its group. The client command `/mapdeaths` printed local history.

A new Overworld with far terrain enabled wrote 563 far-terrain records into the map cache using the Nov 22 surface API. A separate save scan added a distant region to the export and left its source region file byte for byte unchanged.

The final package ran on Horizon SMP with a copy of the existing map. The live server opened the map and waypoint list and displayed textured radar icons. The original cache paths and waypoint records were present. The main map data matched its pre-test hashes.

## 0.1.10

The package passed the Horizon registry checker and built with Freecam+ 2.0.5 on Horizon Nightly `8f83e5c`, Minecraft 26.3. The final native build is `native-8f83e5c-6995a5ecf9ad`. On the pinned SDK, 140 tests passed and three were ignored.

In disposable worlds, the UI was exercised in English at 1920 × 1280 GUI units and in Russian at 480 × 320. The tests created a waypoint, searched for it with the keyboard, opened the map and sidebar context menu, centered on a waypoint, exported PNG terrain, changed a setting in both directions, dragged a settings slider, opened radar categories and minimap placement, and returned to the game from the waypoint list. A separate local regression check confirmed that the save scan still exports distant terrain and leaves the original region file unchanged.

The final build opened the world map and waypoint list on live Horizon SMP using an isolated copy of the existing profile. All prior cache paths and waypoint records were present. The main launcher profile now selects the tested native build. All five original map data files and the Freecam+ package matched their pre-install hashes.

## 0.1.9

The package passed the Horizon registry checker. Horizon Nightly `8f83e5c` built it with Freecam+ 2.0.5 on Minecraft 26.3 as `native-8f83e5c-aad034f744cf`. On the pinned SDK, 140 tests passed and three were ignored.

In a local save, the scan added a region at block coordinates (8192, -4096) that the client had never visited. The region appeared in a 512 × 512 PNG export after the scan and its source file retained its original SHA-256 hash. The merge test verifies that known colors and heights survive a scan while gaps and a separate dimension can be added. The local radar displayed textured 3D sheep, villager, and iron golem icons.

On Horizon SMP, the radar rendered textured 3D mobs and both the world map and waypoint list opened. The isolated test profile found every original waypoint record and cache path. The server save was outside this check. The main launcher profile now selects the tested native build. The five existing map data files and the Freecam+ package matched their pre-install SHA-256 hashes.

## 0.1.8

The package passed the Horizon registry checker and ran with Freecam+ 2.0.5 on Minecraft 26.3 and Horizon Nightly `8f83e5c`. The final native build was `native-8f83e5c-262722ca4d25`. On the pinned SDK, 139 tests passed and three were ignored.

The LAN run exported one PNG from the world map, then imported a copied Xaero `world-map/client.cfg` and the client's selected profile. The game applied the PNG preferences, disabled waypoint visibility and separate world map cave height. The second export wrote four 512 × 512 region PNGs. The export regression test covers night tint, claim colors, negative region coordinates and cleanup after a failed split export.

The final build opened the world map and waypoint list on Horizon SMP with a copy of the existing data. The existing map cache paths and all original waypoint records remained present. The update to the main profile preserved all five map data files byte-for-byte and verified the Freecam+ package hash.

## 0.1.7

Horizon Nightly `8f83e5c` built Kadir's Map 0.1.7 and Freecam+ 2.0.5 together as `native-8f83e5c-11b3350a9ce5`. The native package checker passed. On the pinned SDK, 137 tests passed and three were ignored.

On Horizon SMP, the new version received the Overworld signal and opened the map and waypoint list on a copy of the main profile. The copied cache paths and all original waypoint records were present. In a second live login, the server's signal switched from a different map selected in the copy to the existing Default map. The server reported no public warps during the check.

The LAN test used two Overworlds with distinct hashed seeds at the same address, kept normal Nether travel in the first world map, automatically chose a separate map for the second Overworld, and restored the first world on a later connection. It verified separate terrain files and waypoints and retained the fixture from the previous version.

The main launcher profile selected the tested build. All five map data files matched their backed-up copies by SHA-256. The Freecam+ package also matched its pre-install hash.

## 0.1.6

Horizon Nightly `8f83e5c` built Kadir's Map 0.1.6 and Freecam+ 2.0.5 together as `native-8f83e5c-525cab6e55b6`. The native package checker passed. On the pinned SDK, 136 tests passed and three were ignored.

The two-client LAN test created a marker in the default server cache, created and selected a named world from the map, and saved a waypoint to the named world. The client reopened in the same named world after a restart. Returning to Default restored the original waypoint scope, and both terrain caches remained present. The regression test also covers separate waypoint groups and death markers.

The main profile selected the checked build. All five existing map data files and the installed Freecam+ package matched their pre-install hashes. Host verification used a local server. Live Horizon SMP and automatic server subworld discovery were outside these checks.

## 0.1.5

The map and Freecam+ 2.0.5 built together on macOS Apple Silicon against Minecraft 26.3 and Horizon Nightly `8f83e5c`. The launcher selected `native-8f83e5c-97a8213514ed` without omitting either mod.

Both release archives passed the native package checker. The test profile opened the existing world and loaded the map. The camera changed its view while the player stood still, and the second U press restored the normal view. All four existing camera runtime tests passed.

The main profile reached the title screen after installation. Options → Mods displayed **Kadir's Map** with the new pixel-art icon and **Freecam+ 2.0.5** with its Russian display name and icon. All files in the original map data directory matched their pre-install hashes. The mod ID remains `trailgrid_maps`.

Multiplayer was outside these checks.
