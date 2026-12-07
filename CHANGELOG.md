# Asylum Changelog

## v0.1.1
made some changes to the reading nook puzzle, corrected an error in the 'constellations' book, improved the parser, and fixed journal corruption mechanic

## v0.1.12
Fixed karm so that it can't be cast when already at 100AP, and entities won't cast it on their first turn.
Changed rmem to have it cost 50% of the resonance pool, rather than being free.
Reworked UI: moved save and laod buttons to bottom corner and removed drop down menus.  Added floating menus with tabs for inventory and grimoire.
Items can now be held in either hand.  For example, you can hold your lantern in your left hand and the quartz in your right.  Dark areas will require the lantern to be equipped in either hand.  Your grimoire is automatically held in your left hand when in combat.

## v0.1.12.1
Added mansion theme music embedded in the HTML itself

## v0.1.13
Added scrying room.

## v0.1.14
Fixed the archive glyph message so it correctly shows 𐜄 reco instead of Ƨ rmem.
Removed a dead duplicate "read the book" trigger.
Fixed the mobile long-press on grimoire glyphs so the description box opens on touch; the press is now 0.5 seconds, matching the phone's built-in long-press vibration.
Quartz now fortifies alignment by 20 points while held in either hand.
Fortify messages: "The quartz fortifies your alignment." / "The fortification fades."

## v0.1.15
Added the OpenDyslexic font files (fonts/) so dyslexic mode works on the live site.
The mansion theme is now served as audio/mansion-theme.mp3 instead of being embedded in the HTML, so the game file is much smaller.

## v0.1.20
The red key puzzle is solved: playing Ballroom Serenade on the ballroom organ (first time) shifts the tone of the room and reveals a rattling sound from one of the pipes. Examining the pipe traces the rattle to the pipe for the note A3, and the red key is found inside it. The red key unlocks the red door at the end of the Dark Hallway, opening the way to the Scrying Room.
Version numbering is now unified: local and public builds share the same version number from here on (previously the repo lagged the local numbering by 4, so the repo jumps from v0.1.15 to v0.1.20).

## v0.1.21
Renamed the Ballroom Serenade audio file from audio/ballroom-serenade.mp3 to audio/ballroom_serenade-organ.mp3 — that file is the organ version, for the ballroom organ. The game now references the new name in both places (the sheet entry and the music map). Most songs will get a distinct audio file per instrument in later chapters, including Astral's Song, under the same song_instrument naming.

## v0.1.22
Per-instrument audio routing: each song is one sheet music item, and the audio file is resolved by the instrument it's played on. The music map now has one key per song per instrument (song_ballroom_serenade_organ, song_astrals_song_piano), and playSong() only plays when a track exists for that instrument — no fallback to another instrument's file. The organ recording is only ever heard on the ballroom organ; playing Ballroom Serenade on the piano plays no song audio until the piano version arrives. The file: field is gone from the sheet entries — the item carries no audio, it lives entirely in the music map.

## v0.1.23
Playing a song seats you at the instrument first: if you play a song without having sat down, the seating text now prints before the song text (piano bench in the Music Room, velvet bench at the ballroom organ). If you already sat down with "play piano" / "play organ", it only prints once. Leaving the room clears it, so it shows again when you return. On the song-first path the seat text is the shortened form — it ends at the keys / pipes, since the song is already chosen and the player isn't thinking about what to play. That way the bench cue (where the Ballroom Serenade sheet music is found) can't be missed.

## v0.1.24
Lore correction in the Constellations book: the First light of the Constellation of The Serpent marked the dawn of the 1st Cycle of the 1st Age (was: The Eye — old lore, retconned). The list of the 7 constellations is unchanged.

## v0.1.25
Ballroom Serenade piano version: the Music Room piano now plays ballroom_serenade-piano.mp3 (already in the repo's audio/ folder); the ballroom organ still plays the organ version. One music line added — no routing change was needed.
Bench fix: the item matcher now prefers the most specific thing the player named — a full-name match beats a single-word match, and among equals the longest name wins — so "examine piano bench" reaches the bench (Ballroom Serenade sheet) instead of the piano. "Examine piano" still reaches the piano.
