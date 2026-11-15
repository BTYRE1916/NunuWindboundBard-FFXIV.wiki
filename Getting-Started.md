# Getting Started

> Windbound Bard v0.43.0 · [Website guide](https://btyre1916.github.io/NunuWindboundBard-FFXIV/guide.html)

Install v0.43.0, play your first song, then edit MIDI, prepare your ensemble and capture a concert through the six Windbound workspaces.

## Install Windbound Bard

You’ll need FFXIV, a compatible Dalamud environment, and the Windbound Bard plugin. The published repository currently offers an install manifest for Dalamud.

1. Launch FFXIV with Dalamud, then enter `/xlsettings` in chat.
2. Open **Experimental** → **Custom Plugin Repositories**.
3. Paste the custom repository URL below, select **+**, enable the entry and choose **Save and Close**.
4. Enter `/xlplugins`, search for **Nunu’s Windbound Bard** and install it.
5. In chat, enter `/windbound` to open the player.

`https://raw.githubusercontent.com/BTYRE1916/NunuWindboundBard-FFXIV/master/Plugin.json`

For a source/development build, use Dalamud’s **Dev Plugin Locations** as described in the [complete manual](https://github.com/BTYRE1916/NunuWindboundBard-FFXIV/blob/master/WindboundBardFFXIV-Complete-Manual.md). Custom repos are third-party software and are not vetted by Dalamud’s main repository.

## Play your first MIDI

1. Use `/windbound` to open the plugin.
2. Go to **BAND → Ensemble** and choose **Solo**.
3. Open **PERFORMANCE → Songs & Playback**. Load the bundled `Bard-37-Note-Calibration.mid` or browse for your own `.mid` file.
4. Choose a Performance instrument and open the full **37-key** Performance interface.
5. Enable **ARM: Direct FFXIV Performance notes**. This is the safety switch that allows notes into the game.
6. Use **TOOLS → Direct Output & Test** to try C4, then press Play in the Performance workspace.

### What does ARM mean?

Without ARM, the timeline may progress without sending notes to FFXIV. Windbound does not restore ARM after a plugin restart—you deliberately enable it for every new session.

## 37 keys. One full range.

Playback uses native FFXIV Performance callbacks. The key reference below is provided for the keyboard diagnostic controls; the plugin does not send global Windows keystrokes to type notes.

The plugin’s default chromatic range is **C3–C6**, corresponding to MIDI **48–84** inclusive. Choose expanded Performance, not mini keyboard mode, and use the matching key mapping.

**DEFAULT 37-KEY STRING**`ZXCVBNMASDFGHJKLQWERTYUIOP1234567890;`

### Reference table

| MIDI | Note | Key |
| --- | --- | --- |
| 48 | C3 | `Z` |
| 49 | C♯3 | `X` |
| 50 | D3 | `C` |
| 51 | D♯3 | `V` |
| 52 | E3 | `B` |
| 53 | F3 | `N` |
| 54 | F♯3 | `M` |
| 55 | G3 | `A` |
| 56 | G♯3 | `S` |
| 57 | A3 | `D` |
| 58 | A♯3 | `F` |
| 59 | B3 | `G` |
| 60 | C4 | `H` |
| 61 | C♯4 | `J` |
| 62 | D4 | `K` |
| 63 | D♯4 | `L` |
| 64 | E4 | `Q` |
| 65 | F4 | `W` |
| 66 | F♯4 | `E` |
| 67 | G4 | `R` |
| 68 | G♯4 | `T` |
| 69 | A4 | `Y` |
| 70 | A♯4 | `U` |
| 71 | B4 | `I` |
| 72 | C5 | `O` |
| 73 | C♯5 | `P` |
| 74 | D5 | `1` |
| 75 | D♯5 | `2` |
| 76 | E5 | `3` |
| 77 | F5 | `4` |
| 78 | F♯5 | `5` |
| 79 | G5 | `6` |
| 80 | G♯5 | `7` |
| 81 | A5 | `8` |
| 82 | A♯5 | `9` |
| 83 | B5 | `0` |
| 84 | C6 | `;` |

Check the player’s **Direct Output & Test** area for the **FULL 37-KEY READY** indicator. If your MIDI contains notes outside this range, use the **FFXIV Optimiser** to inspect and shift tracks.

## Commands worth knowing

| Command | Purpose |
| --- | --- |
| `/windbound` | Open or close the main window |
| `/windbound stop` | Stop local MIDI playback |
| `/windbound recover` | Emergency local reset; ARM is needed again |
| `/windbound resetmidi` | Alias of local emergency recovery |
| `/windbound midipanic` | Release held live MIDI notes |
| `/windbound hud` | Toggle the compact HUD |
| `/windbound hud show` | Show the compact HUD |
| `/windbound hud hide` | Hide the compact HUD |

**ARM ALL BARDS**, **SET PARTY TRACKS** and **START ENSEMBLE** are UI buttons rather than chat commands.

## From duet to octet

Use native FFXIV Ensemble for coordinated starts. Each Bard needs the same plugin version, the identical MIDI available locally, a Performance instrument and the expanded keyboard.

### On the conductor

1. Be the actual in-game party leader ; choose Conductor under BAND → Ensemble.
2. Load the MIDI into your Ensemble library.
3. Assign each track/channel to a Bard; use **SET PARTY TRACKS**.
4. Use **SET PARTY INSTRUMENTS**, or Concert Director’s **PREPARE ENTIRE ORCHESTRA**.
5. Press **ARM ALL BARDS** and wait for readiness acknowledgements.
6. Press **START ENSEMBLE — FFXIV Ready Check**.

### On each follower

1. Select **Follower** and enable the native Ensemble option.
2. Permit leader MIDI/instrument sync and optional ARM control as desired.
3. Ensure the same MIDI file exists in that client’s library and Performance is ready.
4. Allow automatic FFXIV Ensemble Ready Check acceptance if appropriate, or accept manually.

**Important:** the conductor sends a MIDI fingerprint, not the actual file; matching file names alone may not be enough. The game’s native cue starts the song, not a party-chat countdown.

## Design your stage

Open BAND → Stage Formations to save and recall the orchestra’s positions, or use the Solo Stage controls without joining a party. The visual designer can save both placement and facing; optional vnavmesh walks to each selected spot. This system is experimental and requires a supported FFXIV/Dalamud build.

1. For ensemble movement, bring the party to the same stage, housing ward and instance. Solo Stage needs no party.
2. Open BAND → Stage Formations. For a band, the actual party leader selects Conductor; for yourself, use Solo Stage.
3. Enable the **experimental** visual designer, anchor your stage, and choose a line, arc, circle or two-row template.
4. Drag performer dots, assign Bards, then **save the diagram**.
5. Only when all clients are idle, out of combat and Performance, explicitly request **SET POSITIONS & MOVE PARTY**.

Movement is opt-in and subject to safety/path checks; it never teleports. In supported builds, the character can face the saved direction after walking to the stage spot. Movement is never an automatic part of MIDI playback.

## Find your tools in Dark Stage

Windbound groups the performance and creative tools into six workspaces. MIDI Workbench is in STUDIO; Concert Capture is in SHOW.

| Workspace | Tools |
| --- | --- |
| PERFORMANCE | Songs & Playback, Instruments, Live MIDI Piano, Guitar Tones |
| BAND | Band Portraits, Ensemble, Stage Formations, Concert Snapshots |
| STUDIO | MIDI Workbench, Piano Academy, Soulweaver Studio, Audio Preview, MIDI Inspector, FFXIV Optimiser |
| SHOW | Showmaster and Concert Capture, including the native capture suite |
| TOOLS | Direct Output & Test and keyboard diagnostics |
| SETUP | Appearance, language, setup and project information |

In **SETUP → Appearance**, select Soul Rose, Void Violet or Aether Cyan, enable reduced motion, or switch back to plain colours.

## Learn a MIDI with Piano Academy

1. Connect a USB MIDI keyboard or synthesizer to Windows, then open **STUDIO → Piano Academy**.
2. Load a lesson MIDI using **Browse lesson MIDI**, or use a MIDI already loaded in Songs & Playback.
3. Select the track and choose **Wait for correct notes** or **Play Along**.
4. Refresh MIDI ports, select your piano, then connect. Turn on the lesson input option.
5. Choose your speed and keyboard range, then open the detachable practice window if desired.

**Rehearsal only:** Piano Academy reads the original MIDI pitches and does not transmit lesson notes into FFXIV. Loop controls apply to Play Along mode.

[Full Piano Academy guide →](Piano-Academy)

## Build an intermission in Showmaster

1. Open **SHOW → Showmaster** after ending MIDI playback and stowing Performance instruments.
2. Refresh your unlocked emotes, search the catalog and create a custom routine with up to 12 steps.
3. Use **Run local** to try it on your own character.
4. For an ensemble, followers select Follower and enable their Showmaster permission. The party leader chooses **CHECK BAND EMOTES**.
5. Review availability and use **GROUP SHOW** when everyone is ready. Missing emotes can optionally fall back to a bow.

Emotes are executed by each player's own client; the conductor's unlocks do not unlock them on other accounts. [Full Showmaster guide →](Showmaster)

## Set up in-game Band Portraits

1. Open the character's Adventurer Plate in FFXIV.
2. In WindboundBard, go to **BAND → Band Portraits**.
3. Press **CAPTURE** beside the matching party member (or your own character in Solo mode).
4. Drag a square **inside the screenshot preview**, then save the selected portrait.
5. The locally saved thumbnail appears beside this character's track and instrument assignments.

**Privacy:** captures are manual and local. Portraits are not sent through the party-chat protocol or automatically shared across PCs.

[Full Band Portraits guide →](Band-Portraits)

## Prepare a MIDI in Workbench

Open **STUDIO → MIDI Workbench**. Import a file, set part instruments, edit notes and use track tools. Split GM drum kits with the custom map, preview with your SoundFont, then export a new MIDI. The source stays intact.

[Full MIDI Workbench guide →](MIDI-Workbench)

## Generate musician parts

Open **STUDIO → Soulweaver Studio**, choose 1, 2, 4 or 8 musicians and analyse a loaded MIDI. Review the generated parts, set instruments / assignments, and export the result.

[Full Soulweaver guide →](Soulweaver-Studio)

## Audition the arrangement

Open **STUDIO → Audio Preview** and select your SF2 SoundFont. Choose original, prepared or selected-track audio. Workbench uses the same SoundFont for enabled-part and solo preview.

[Audio and MIDI input guide →](Audio-Preview-and-Live-MIDI)

## Record the concert

Open **SHOW → Concert Capture**, choose **Native Windbound capture suite** and launch the background engine. Build a scene, configure audio and select MP4 or MKV under **Video, encoding and storage**. Apply settings with outputs stopped. Finish recordings with **Stop & Save**.

[Full native capture guide →](Concert-Capture)

## When the song falls silent

| Symptom | Try this |
| --- | --- |
| Timeline runs, no sound | Check ARM, full Performance UI, instrument, enabled tracks and C3–C6 range. |
| “Already running” | Stop notes and stage movement, then run `/windbound recover`. ARM again. |
| Follower stays silent | Check party leader, same MIDI fingerprint, track assignment, follower role and instrument readiness. |
| Notes sound wrong | Inspect the track octaves, instrument tags and FFXIV Optimiser suggestions. |
| Stage dot won’t move | Check vnavmesh, follower opt-in, the same ward/instance and a walkable destination. |
| Installer returns 404 | Check the repository manifest URL, release tag and exact installer asset filename. The repository Plugin.json controls the download; changing it does not require repacking the ZIP. |
| Installer says disk full | Check the Windows drive containing %TEMP% and installedPlugins. Other-drive free space does not change the extraction path. |
| Bassdrum selects Bongo | Use v0.42.5 or newer. The name matcher recognises Bassdrum as Bass Drum (ID 12); Bongo is ID 11. |
| MP4 or HD preview controls unavailable | Stop capture outputs, shut down the idle engine and relaunch the bundled engine. |

For full diagnostics, recovery workflows and beta testing, use the [official GitHub Wiki](https://github.com/BTYRE1916/NunuWindboundBard-FFXIV/wiki). Before sharing reports, remove sensitive local paths or character details.

[Browse frequently asked questions →](FAQ)
