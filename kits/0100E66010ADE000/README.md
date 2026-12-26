# Crysis Remastered (`0100E66010ADE000`)

Switch update 1.8.0 (`v524288`), SDK 10.8.0. CryEngine with NVN graphics and FMOD.

## Status

**Android bring-up.** Earlier local tests with the campaign transport fix reached the first checkpoint in Contact from a fresh save on both drivers. Night vision rendered after the Vulkan `DrawTexture` fix.

On 2026-12-11, a local build with #1273, #1266 and #2670 played the start of Contact on both drivers, starting from a fresh pipeline cache. Night vision was on and off, and the game held 30 fps. No objects vanished, and no black frames appeared after the first frames of the level load.

## What the app has to bring

The runs below used an app that has all of this. An app without it cannot play the game right. The kit offers the three switches as options and recommends them on every phone, so they are on unless the player turns them off; the app still has to have them.

- **The shader reader.** Nearly all of the game's shaders are in CryEngine `CPCK` v10 caches. Peanuts Native's core branch reads them (`crates/shader-split/src/extract/cpck.rs`); the `dev` branch does not until [#1273](https://github.com/igawa6/peanuts-native/pull/1273) lands.
- **The shaders in the program.** 13 shaders, 1 of them compute, are in `main` and in no RomFS file, each in a record that begins with `Shader`. The core branch reads them since `c4b527cce4` ([davdxpx/peanuts-native#250](https://github.com/davdxpx/peanuts-native/pull/250)). Without the compute shader, objects vanish a second or two after the camera stops.
- **The larger limit for small archives.** Without it the Rust splitter stops at an archive that expands more than 16 times. The core branch has it since `c991e811f1` ([davdxpx/peanuts-native#258](https://github.com/davdxpx/peanuts-native/pull/258)).
- **`DM_VK_UB_ROUND=1`.** The colour-grading pass sometimes binds 64 of the 128 constant bytes its shader reads, and the 3D picture turns black for a frame or more. The core branch has the switch, off by default; for `dev` it is [#2670](https://github.com/igawa6/peanuts-native/pull/2670).
- **`DM_VK_TEX_WRITE_OWNED=1`.** Without it the distant mountains are flat black shapes. The core branch has it since `ea5127cfbb` ([davdxpx/peanuts-native#182](https://github.com/davdxpx/peanuts-native/pull/182)), off by default.
- **`DM_VK_DRAW_TEXTURE=1`.** The core branch skips NVN's `DrawTexture` without it, and says nothing in the log. The game draws with it three times a frame, for the sun rays. Without it the sky is washed out and pink.

## Tested on

AYANEO Pocket FIT, Adreno 750, 11.0 GiB RAM reported by Android 14.

- Qualcomm system driver `0x802fa018` (build `43c70540de`), Vulkan 1.3.128.
- Turnip T30 `26.3.0-T30-1.4.359`, driver `0x6802063`, Vulkan 1.4.359.
- Turnip `27.0.0-R2` (Mesa 27.0.0-devel), driver `0x6863063`, Vulkan 1.4.367.

AYN Odin 2 and AYN Thor, Adreno 740, Turnip 27.0.0-R2 (Vulkan 1.4.367), 2026-12-24, base and update imported and prepared by the app, handheld mode: about 30 minutes of play on each through the first beach and the gorge. 5-second windows under 29.8 fps only held a checkpoint reload or a switch to another app. The highest GPU p90 on the Thor was 27.8 ms, with 0 audio underruns after start-up on both.

2026-12-25, Odin 2, handheld mode, with the wait for the occlusion counts and `fps_limit 30` below: 10 minutes from the fall to the gorge, with binoculars, cloak and gunfire: 30.0 fps in play, GPU p90 at most 25.0 ms, 0 audio underruns.

The same day, a tour of ten later levels on the Odin 2 (`tank`, `mine`, `village`, `core`, `harbor`, `rescue`, `island`, `sphere`, `fleet`, `ice`). Each level was started once with the developer command `map` and played for about a minute (walking, turning, firing). The lowest 5-second window in play was 29.8 to 30.0 fps, except one of 26.7 fps in `ice`, at a fall from a cliff and the checkpoint reload after it. In `island` only the opening film was seen. The pictures of `core`, `harbor`, `mine`, `tank` and `sphere` match a PC emulator's at the same place. `fleet` was not compared: the PC emulator showed a black picture.

The [Android smoke route](profile/smoke.tsv) uses the input sequence from the fresh-save tests. Both night-vision runs reached frame 2,400 before the next input at 76 s on Qualcomm and 79 s on Turnip.

2026-12-25, a later session on the Odin 2, with the shorter FMOD wait below: about 14 minutes of play in `rescue` and `village` (walking, turning, firing), 29.8 to 30.0 fps in every 5-second window but one a run in `village` (29.4 fps, the sound load below), 0 audio underruns in play. Both levels were started with `map`.

2026-12-25 (UTC), Odin 2, on the core branch at `dce00ab1a` plus [davdxpx/peanuts-native#258](https://github.com/davdxpx/peanuts-native/pull/258), with the three switches on: the app imported and prepared the game (11,945 shaders, 4 min 36 s after the import), then 10 and a half minutes of play in `rescue` and `village`, both started with `map`. 29.8 to 30.0 fps in every 5-second window in play but one of 29.5 (a frame of 113 ms just before the player died), GPU p90 at most 25.1 ms, 0 audio underruns. The pack was made with an earlier state of this profile, without the rows for the file reader and for the shorter FMOD wait.

## Builds

| Version | Display | `main` | `sdk` |
|---|---|---|---|
| `v524288` | 1.8.0 | `45ce2b6625a3577162a1015d9f358ab6` | `2f08862a30911f87a13b11f7dd0f509d` |

## Starting a new campaign

CryNetwork's campaign server asks the offline socket service for a UDP socket. The service returns `ENETDOWN`, and starting a new campaign can return to the menu. The [profile's rewrite row](profile/patches.tsv) selects CryNetwork's in-process transport for the matching 1.8.0 `main` build and preserves the port. The packer applies the row when it rewrites the player's module.

## The menu's lock

A menu choice runs inside the Flash player's lock on the main thread. When the choice loads a level, the load waits for the render thread, and the render thread waits for the same lock to draw the menu. The [rewrite rows](profile/patches.tsv) let the draw try the lock for about 0.1 s and then skip that one draw. Crysis 2 and 3 Remastered stopped for good on this; it was not seen in this game, which has the same code.

## Handheld by default

The fall towards the island and the sea under it are the heaviest scenes of the first level (7,000 to 9,200 draws). On the AYN Odin 2 (Adreno 740, Turnip 27.0.0-R2) they took 32 to 34 ms of GPU time a frame docked (1440x900), and the frame rate dipped to 28.9 fps. Handheld (1152x720) took 26 to 29 ms and held 30 fps. The profile's `screen_mode always` makes handheld the default; the player can still pick docked. `DM_VK_FAST_SHADERS=1` made no difference to GPU time at eight headings on the shore (10.7 to 21.3 ms with it on or off).

An idle fall ends on land, and the game starts the intro again.

## The wait for the occlusion counts

The game draws a box for each object, counts the samples that pass and hides the objects that count none. Its main thread waits for the counts until 18 ms after the boxes were sent. When they come later, it hides nothing and draws every object. The next counts then come later still, and the game can stay in that state.

On the Odin 2, with the binoculars up in the gorge after the first beach, 153 of 160 waits gave up, most of them 2 to 4 ms before the counts came: 12,300 draws, 34 ms of GPU time and 26 fps with a rock over the picture. A limit of 28 ms was not enough: 78 of 220 waits still gave up on the first beach. The [rewrite row](profile/patches.tsv) lets the wait last until the counts are there, 100 ms at most.

| Binoculars up | Limit 28 ms | Limit 100 ms |
|---|---|---|
| First beach: waits that gave up | 78 of 220 | 0 of 160 |
| First beach: draws a frame | 3,689 | 1,623 |
| First beach: GPU time, 90 % of frames | 35.2 ms | 11.5 ms |

In the gorge, 0 of 196 waits gave up at 30.0 fps (11.5 ms of GPU time). `DM_VK_SYNCLOG=<lines>` prints each wait and whether it timed out.

## Even frames at 30 fps

The game asks for a new picture on every refresh of the screen (present interval 1) and holds 30 fps with a timer of its own. The host aimed its present times at 60 fps, so nothing kept the frames on every second refresh: the average said 30.0 fps, but some frames stayed up for three refreshes and others for one. `fps_limit 30` in the profile puts the present times on steps of two refreshes ([DM_VK_PRESENT_GRID](../../peanuts-docs/reference/env_switches.tsv)).

On an AYN Odin 2 (60 Hz, Turnip 27.0.0-R2), first beach and gorge:

| | Frames on screen for 1 / 2 / 3 / 4+ refreshes | Uneven |
|---|---|---|
| Without the limit | 1,591 / 16,018 / 624 / 57 | 12.4 % |
| With the limit | 0 / 17,675 / 25 / 0 | 0.14 % |

The 25 late frames come one at a time, about every 700 frames in any scene. That fits a timer in the game that runs a little slower than the screen; it has not been proven.

## A level that never finished loading

The thread that reads files stops when more than 10 MB of read data waits to be unpacked, and puts the request back in its queue. Unpacking makes room again but wakes nobody: the thread goes on when a new request comes. When the main thread waits for a file that is in that queue, no new request comes. Fast storage fills the 10 MB sooner.

On the Odin 2, "Recovery" (`map village`) stayed on its loading screen in 2 of 2 starts. A thread dump and the game's memory showed the main thread waiting for `levels/village/terrain/cover.ctc`, 13 requests with that one last in the reader's queue, 0 bytes waiting to be unpacked, and the reader asleep. With the rows, 13 of 13 starts loaded, in 30 to 40 s.

The [rewrite rows](profile/patches.tsv) let the thread look again every 5 ms while its queue holds requests. The 10 MB limit stays. The engine of Crysis 3 Remastered (`0100CD3010AE2000`) wakes the thread when room is made, so it has no such row.

## A dialogue that stopped for good

A sound loaded in the background has three flags: 1 background, 2 loading, 4 loaded. The game stores 1, asks FMOD to load, and only then sets 2, with no lock. When FMOD's loading thread is done first, 2 comes back after 4 and stays: the game waits for ever for a voice that is loaded, and the dialogue, with the script behind it, never gets past that line. In this game the suit stayed in "MALFUNCTION" on the first beach and the next objective never came: on the Odin 2, 2 of 8 loads of the first checkpoint stopped, and one was read live (flags 7, FMOD's own state ready). The [rewrite rows](profile/patches.tsv) store both bits before FMOD is asked and drop the late write. With them, 24 of 24 loads on the same Odin 2 played all nine lines.

## Shaders

The CPCK v10 reader is needed for shader preparation. The local split found 13 unique shaders without it and 11,945 with it (2,181 vertex, 9,763 pixel and 1 compute shader). [CPCK reader and split results](https://github.com/igawa6/peanuts-native/pull/1273)

The profile's shader map records stages, hashes and source locations. The Android packer builds the Vulkan library locally from the player's files.

On the local 1.8.0 package, the full split took 28.15 s and the targeted split took 10.88 s. The [file list](shaders/base/shader_files.tsv) names 14 RomFS archives. The four shader tables matched between the splits.

## Found on this game

- **Night vision on Vulkan.** The scene could turn black while the HUD stayed visible. The `DrawTexture` fix restored the scene in the local Android test on an AYANEO Pocket FIT with the Qualcomm system driver. [Vulkan fix and comparison](https://github.com/igawa6/peanuts-native/pull/1266#issuecomment-7483946853)

- **Objects vanished when the camera stopped.** Objects, fire and characters disappeared a second or two after the camera stopped, on both drivers. The split had left out the engine's compute shader in `main`, and without it the game's occlusion results read 0 samples. The split fix (`cry_record` in `packer/shader_split.py`) comes with #1273.

- **Black palm crowns, then a black 3D picture.** The 3D picture went black for one frame or several while the HUD stayed visible, and this happened more often the longer the game ran. The game sometimes binds the constants of its colour-grading pass with 64 of the 128 bytes the shader reads, and Vulkan read zeros past them. The replay's 256-byte rounding of uniform buffers fixes it: [#2670](https://github.com/igawa6/peanuts-native/pull/2670) (`DM_VK_UB_ROUND`). On Turnip 27.0.0-R2, 30-second windows counted 0 black frames in 16,341 with the rounding and 20 in 3,620 without it.

- **A washed-out pink sky.** Seen on the core branch in `rescue`. The game blurs its 288x180 sun-ray mask in three passes: it draws each one into a corner of the window's image and brings that corner back with `DrawTexture`. The core branch leaves `DrawTexture` out unless `DM_VK_DRAW_TEXTURE=1`, so the mask stayed unblurred, with the whole sky at full strength, and the tone mapping added it to the picture. With the switch on, the sky is blue with clouds, as on the PC emulator.

- **Black mountains.** The distant mountains were flat black shapes in the haze. The game fills the tiles of its terrain texture pool with zeros by a buffer copy and writes the level's tiles into them from the CPU later, and those later writes never reached the images. `DM_VK_TEX_WRITE_OWNED` copies them in. At the first checkpoint on Adreno 740 with Turnip 27.0.0-R2, the mountain has its rock texture and moonlight with the switch on and is black with it off, at 30.0 fps both ways.

## Short stops while the sound engine catches up

FMOD Studio's flush makes the main thread sleep until FMOD's update thread has gone round twice, and it asks for a round itself only when the mixer asked for none in the last 51 ms. The [cut](profile/patches.tsv) makes it ask after 1 ms. Crysis 3 Remastered has the same code, and the measurements that found it.

Frames over 45 ms on an Odin 2, one run before and three with the cut:

| | before | with the cut |
|---|---|---|
| `rescue`, while the level opens | 122, 72, 459, 680 and 173 ms | 142 to 171 ms at most, two or three shorter ones |
| `rescue`, in play | 64 and 57 ms | none |
| `village`, while the level opens | 121, 436 and 164 ms | 214 to 252 ms at most, two or three shorter ones |
| `village`, in play | 54 and 160 ms | one of 111 to 137 ms |

The one left in `village` comes at the same moment each time: the main thread waits for FMOD to load a sound. `PN_LOCK_SPIN=50`, which Crysis 3 needs, changes nothing here: the threads of this game sleep on a lock fewer than 15 times a second.

## Blue edges on shaded rocks are the game's own

In `rescue`, a rock in the shade has a strong blue rim where it is seen almost edge-on against the sky. A PC emulator draws the same rim on the same rock.

## Open

- In `rescue`, a patch of leaves on the ground had one straight edge. It stays with the ground when the view turns. The PC emulator shows the same kind of leaf patches; that exact spot was not compared.
- Rerun the smoke route on the current Android build. The 2026-12-11 logs come from manual play.
- Campaign startup still depends on the profile's transport patch. It may no longer be needed with a local UDP socket ([#667](https://github.com/igawa6/peanuts-native/issues/667)); a start without it has not been tried.
- The full split reported CRC errors in terrain texture archives. All 11,945 expected shaders were still found.
