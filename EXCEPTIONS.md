# EXCEPTIONS (Mustafa Ismail mujawwad, surahs 011-020 block)

Every line is a deliberate departure from the default cut. Source for all: https://cdn.mp3quran.net/audio/mustafa-ismail/r2/NNN.mp3 (one master per surah).

- 011084: 166.53 s long. Ayah 84 was cut at the midpoint (5036.65 s) of the 10.6 s pause before it. Inside the file the long internal silences (14.9 s and 19 s among them) are the sheikh's own pauses and are left as the master has them. The bottom of the 14.9 s gap was checked and is clean (no speech).
- 015099: endpoint trim, trailing silence 7.53 s shortened to 2.0 s (last file of the surah; ceiling rule).

- 016001: endpoint trim, lead silence 3.75 s -> 1.5 s (endpoint trim rule).
- 016128: endpoint trim, tail silence 9.96 s -> 2.0 s (endpoint trim rule). The shipped tail measures about 2.5 s of silence because the master's noise floor there sits above the trim threshold; speech is complete (all 8 words of the ayah).
- 016010: boundary moved from 407.88 to 416.34, the midpoint of the pause 409.47-423.21. The old cut sat inside the end of ayah 9, so the file opened mid-ayah 10 ("منه شراب ومنه شجر"). The live file now opens "هو الذي أنزل من السماء ماء لكم".
- 016016: boundary moved from 833.65 to 835.16. Ayah 15 ends with "تهتدون" at 835.25 and ayah 16 "وعلامات" begins at that point with no pause between them (the join is continuous, 65-78 dB throughout), so the cut sits at the quietest 20 ms point at the junction. The old cut opened the file with the tail of ayah 15.
- 016121 and 016123: the master repeats. 016123 (215.4 s) carries the return block for ayat 120-123 and 016121 (119 s) carries a return to 120+121; the repetition stays in the file of the last ayah before the return, as agreed.
- 016 whole surah: the old live 128k set was a broken 385 s second pass over 121-128. Replaced with a full re-cut of all 128 files from the master: one gain per level region, -19.0 LUFS integrated (128k TP -8.0, 64k TP -7.5), gains -4.2 / -4.7 dB, no limiter.
- 017111: endpoint trim, tail silence 8.93 s -> 2.0 s (endpoint trim rule).
- 017 whole surah: re-cut from the r2 master (5788.92 s, stereo -15.4 LUFS, TP -2.1). One gain for the surah region: -3.2 dB (128k, TP -5.8) / -3.6 dB (64k, TP -5.5), -19.0 LUFS integrated, no limiter. 111 files.
- 017 boundaries: 107 at pause midpoints, 3 keep-far. Nineteen boundaries moved more than 1 s from the old cuts (005, 008, 020, 021, 025, 026, 027, 036, 041, 043, 045, 056, 059, 064, 068, 071, 098, 102, 106); each was re-checked with ASR word timestamps and lands in a pause. 017027 at 1476.25 sits 0.06 s into the final madd of the preceding word, inside ASR timestamp tolerance. 017031, the one boundary flagged by the level check (speech both sides at -25 dB), matches the old cut within 0.13 s.
- Note: the commit subject for this surah reads "017 An-Nahl"; 017 is Al-Isra (An-Nahl is 016). Content and paths are correct; only the subject line is mislabelled.

- 073017 and 073018: Al-Muzzammil 17 and 18 are each recited twice on the master, both passes complete. Both renditions are kept inside the ayah's own file, in time order, per the user's ruling that a repeated passage is the recitation and is never removed. 073017 = pass 1 (344.52-365.11, boundary at the midpoint of the 8.66 s pause) + pass 2 (384.42-408.52), 44.69 s. 073018 = pass 1 (365.11-384.42) + pass 2 (408.52-430.63), 41.42 s. Same name, same file count.
- 069 Al-Haqqah 38-43 and 011 Hud 84: the master carries an incomplete first attempt before the complete rendition (069: 38, 39, 40 and the head of 41, stopping at "وما هو بقول"; 011084: the first part of ayah 84, stopping at "من إله غيره"). An incomplete attempt is neither a repeat nor a full ayah, so it is in no ayah file. The removed spans are recorded in recut_log.tsv (069: 788.27-942.66 = 154.39 s, which also contains a complete pass of 38-43 before the shipped pass from 38; 011: 5066.38-5109.10 = 42.72 s).
