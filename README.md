# Air Piano

Pull a string between your hands and hear a piano. The length of the string sets the note, across all 88 keys.

**Play it:** https://srikarsudarshans.github.io/air-piano/

## How to play

Use **Edit** to add, move, stretch and remove strings. Use **Play** to lock them, so you can only play.

- **Pull:** pinch thumb and index finger on both hands, then pull apart. Open your fingers to leave the string there.
- **Play:** move an index finger down through a string. Faster is louder, and lifting back up is silent.
- **Retune:** pinch one end, hold, and stretch.
- **Move:** pinch the middle.
- **Remove:** pinch the same end twice, quickly.
- **Drums:** press **Drums** for eight pads. Flick an index finger down on a pad to hit it. In Edit, pinch or drag a pad to move it. Keys 1 to 8 work too.
- **Lock notes together:** say "A four and F three lock", and F3 sounds whenever you play A4. Say "unlock A four" to stop.
- **Save:** press **Songs** to save your strings under a song name and open them later. Songs are kept in your browser.
- **By voice:** press the microphone and say a note, like "A four" or "C sharp five", and its string pops up. Also: "remove A four", "play A four", "undo", "clear", "edit", "play", "save as (name)", "open (name)". Works in Chrome and Safari.
- **Without a camera:** drag to draw strings, then tap or swipe in Play. Keys 1 to 9 play strings from lowest to highest.

## Run it locally

There is no build step. Browsers only allow the camera on `https` or `localhost`:

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Privacy

Hand tracking runs in the browser. No video is recorded or uploaded. Voice commands are off until you press the microphone, and use the browser's speech service, which may send audio to its maker.

## Files

- `index.html`: the whole app
- `piano/`: piano samples

The hand tracking library and models load from the jsDelivr CDN when the camera starts.

## Credits

- Hand tracking: [MediaPipe Hands](https://www.npmjs.com/package/@mediapipe/hands) 0.4.1675469240 by Google, Apache License 2.0
- Piano: [Salamander Grand Piano V3](https://archive.org/details/SalamanderGrandPianoV3) by Alexander Holm, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/), shortened and converted to MP3
- Inspired by the air string videos of @yurii17k and @alapanxart
