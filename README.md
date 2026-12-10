# Doudou Loaf Point-Lines

A cat in loaf position, drawn with nothing but points and short lines in WebGL. It breathes, blinks now and then, licks its lips, turns its head toward your cursor and purrs if you let it. The whole thing is one HTML file.

I wanted to see how far I could get without any models, textures or libraries, so every part of the cat (fur colours, stripes, ears, eyes, tail) is generated from code.

Live demo: https://bipashabi.github.io/REPO-NAME/

## Running it

Just open `cat.html` in a browser. If you'd rather serve it:

```bash
python -m http.server 8000
```

Then go to `localhost:8000/cat.html`.

Browsers block audio until you interact with the page, so click anywhere (or press a key) to start the purr. There's also a button in the bottom right corner to mute it.

## Controls

- Move the mouse (or your finger) to rotate the view a little
- Click or press a key to start the purr
- Space pauses everything, including the sound

## How it works

The cat is a few hundred thousand points sampled on ellipsoids (body, head, ears, tail and so on). Each point gets a colour from some simple maths: sine waves for the tabby stripes, a smooth falloff for the white bib and muzzle, and a bit of random variation so it doesn't look flat. Fur is a separate set of short line strands drawn on top with some transparency.

Every point also carries a part ID, and the vertex shader uses it to move that part. The body swells slightly when it breathes, the eyelids close on a blink, and the tongue follows a curve around the mouth when it licks. Blink and lick timings are random within a range, so it doesn't loop in an obvious way. The random number generator is seeded, so the cat looks the same on every load.

The purr is made live with the Web Audio API. A 26 Hz pulse and a few harmonics give the rumble, filtered brown noise adds the chest and throat sound, and a slow 0.25 Hz wobble matches the breathing animation. There are no audio files.

## Tweaking it

There's a `CFG` object at the top of the script:

```js
const CFG = {
  density: 1, fur: 1,
  blinkEvery: [3, 7],
  lickEvery:  [7, 13],
  purrVolume: 0.55, purrHz: 26,
};
```

`density` and `fur` control how many points and fur strands get generated. Lower them if it runs slowly on your machine. The blink and lick values are in seconds. The colour palette is right below it in `C`.

## Built with

Plain JavaScript, WebGL 1, GLSL and the Web Audio API. Tested in Chrome, though it should work in any current browser with WebGL.

## License

MIT
