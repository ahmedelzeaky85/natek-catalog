
## Per-line audio file names (trap, learned 2 Jan 2027)

The app builds a line-audio url as `lineAudio.base + lineAudio.prefix + "-line" + pad3(n) + "." + ext`.
So the files in `prepNN/lines/` (and `dayNN/lines/`) must be named `prepNN-lineNNN.mp3` / `dayNN-lineNNN.mp3`,
NOT `<lesson id>-lineNNN.mp3`. A publish with the wrong names passes every other check and 404s every
line-play button; the decode gate is what catches it.
