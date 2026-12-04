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
