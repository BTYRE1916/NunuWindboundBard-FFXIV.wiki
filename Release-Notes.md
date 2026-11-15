# Release Notes

> Windbound Bard v0.43.0 · [Website guide](https://btyre1916.github.io/NunuWindboundBard-FFXIV/release-notes.html)

From the native capture engine to MIDI Workbench: follow the latest additions and the earlier tools that make up today’s Windbound studio.

**Current published build: 0.43.0.0.** Release tag `0.43.0`, published 14 November 2026. [Open the published release →](https://github.com/BTYRE1916/NunuWindboundBard-FFXIV/releases/tag/0.43.0)

## v0.43.0 — MIDI Workbench

A native MIDI preparation tab with piano-roll note editing, track tools, drum maps, undo/redo, C3–C6 adaptation, beat-aware quantization, SoundFont preview and MIDI/LRC export. Tempo, octave metadata and Unicode titles are preserved through export.

[Explore Workbench →](MIDI-Workbench)

## v0.42.5 — Bassdrum name mapping

Bassdrum spelling variants select Bass Drum (ID 12), while Bongo remains 11. Specifically named percussion parts take priority over GM drum-note guessing.

[Instrument mapping help →](FAQ#why-did-bassdrum-used-to-load-bongo)

## v0.42.4 — MP4 output and HD capture preview

MP4/MKV recording and replay output selection, 540p/720p/1080p preview choices, adjustable preview refresh rate and a separate large preview window.

[Recording and preview guide →](Concert-Capture)

## v0.42.3 — Memory-load startup fix

Bundled capture paths resolve through the plugin’s Dalamud assembly location, so configuration can load correctly when Dalamud loads the DLL from memory.

[Engine update help →](FAQ#why-are-mp4-or-hd-controls-missing-after-an-update)

## v0.42.0–0.42.1 — Native Windbound capture suite

Separate Windows capture and encoding engine, plugin-side scene and output controls, source transforms, audio mixing, replay and streaming controls. Solution and package-source fixes support building both projects.

[Meet the native suite →](Concert-Capture)

## v0.39 — Dark Stage UI

Six grouped workspaces (PERFORMANCE, BAND, STUDIO, SHOW, TOOLS, SETUP), an illustrated concert header, status chips, optional neon accents, a plain-colours fallback and reduced-motion controls. The existing playback engine and party protocol remain unchanged in this update.

[Navigate v0.39 →](Getting-Started#find-your-tools-in-dark-stage)

## v0.38.1 — Full Showmaster emote library

Select from emotes unlocked on the conductor's character, check follower availability, choose bow fallbacks or skip missing actions and start group routines only between songs.

[Showmaster guide →](Showmaster)

## v0.38 — Piano Academy and Showmaster

Original-range MIDI falling notes with 88-key lessons, wait/play-along modes and a detached practice view; plus choreographed intermission emotes.

[Piano Academy →](Piano-Academy)

## v0.37.3 — Band portraits and crop fix

Dedicated portrait manager visible even in Solo mode, local Adventurer Plate capture and a draggable square crop selection.

[Band Portraits →](Band-Portraits)

## v0.37.1 — Native instrument-switching improvements

Wait for the previous Performance instrument to stow before changing models, with native unequip and safe retries. Still requires verification against the installed game build.

## v0.36.1 — Aligned instrument icons

Corrected the display offset for the game's Performance icons; instrument IDs and MIDI logic remain unchanged.

## v0.35 — Solo Stage and automatic facing

Standalone stage movement without a party and facing controls for saved band formations, using optional vnavmesh navigation.

[Stage Formations →](Stage-Formations)

[Download current release →](Downloads)

[GitHub release history →](https://github.com/BTYRE1916/NunuWindboundBard-FFXIV/releases)
