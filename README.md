# Air Piano

Pull a string between your hands and hear a piano. The length of the string sets the note, across all 88 keys.

**Play it:** https://srikarsudarshans.github.io/air-piano/

## How to play

- **Pull:** pinch thumb and index finger on both hands, then pull apart. Open your fingers to leave the string there.
- **Play:** pass your open fingertips through a string. Faster is louder.
- **Retune:** pinch one end, hold, and stretch.
- **Move:** pinch the middle.
- **Remove:** pinch the same end twice, quickly.
- **Without a camera:** drag to draw strings, then tap or swipe in play mode. Keys 1 to 9 play strings from lowest to highest.

## Run it locally

There is no build step. Browsers only allow the camera on `https` or `localhost`:

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Privacy

Hand tracking runs in the browser. No video is recorded or uploaded.

## Files

- `index.html`: the whole app
- `piano/`: piano samples

The hand tracking library and models load from the jsDelivr CDN when the camera starts.

## Credits

- Hand tracking: [MediaPipe Hands](https://www.npmjs.com/package/@mediapipe/hands) 0.4.1675469240 by Google, Apache License 2.0
- Piano: [Salamander Grand Piano V3](https://archive.org/details/SalamanderGrandPianoV3) by Alexander Holm, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/), shortened and converted to MP3
- Inspired by the air string videos of @yurii17k and @alapanxart
