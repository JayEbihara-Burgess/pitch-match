# Pitch Match

A browser karaoke trainer. Load a song or (ideally) an isolated vocal, and it maps the melody as a scrolling piano-roll. Sing along to see your pitch drawn over the original live, with karaoke lyrics that fill in at the speed they're sung. Afterwards you get coaching on sharp/flat tendency, timing, dropouts and scoops, phrase by phrase.

**Live app:** https://jayebihara-burgess.github.io/pitch-match/

## Features
- Live pitch tracking from the microphone (YIN algorithm), with real-time "higher / lower" cues and optional spoken cues
- Scoring of a recorded take, which is lined up with the original automatically
- Karaoke lyrics, auto-synced to the detected notes, plus tap-to-sync and timing nudges
- Scrubbing: drag the lane, ±5 s, previous/next phrase, and tap a word to jump
- Practice at 0.5×–1× speed without changing the key
- Option to let any octave count, for singing songs outside your range

## Tips
- Wear headphones so the track doesn't leak into the mic.
- Isolated vocals track far better than full mixes.
- The microphone needs https (GitHub Pages provides it) or `localhost`.

Everything runs in the browser, and no audio leaves your device.
