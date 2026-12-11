# Toy-brick train that builds itself: three AIs, one reference

Step 1: ChatGPT makes a reference photo. Step 2: three AIs get the same photo and the same prompt, and each one writes a 3D scene where the train snaps together brick by brick, with a live part counter.

> Works in: ChatGPT (image), Claude Opus 5.5, Astra 6.2, Neon 4 · Mode: builds a file, nothing else · Added: 07.12.2026

![Reference, Opus 5.5, Astra 6.2, Neon 4](assets/train.gif)

## Prompt 1: the reference image (ChatGPT)

```
Studio product photo of a sleek futuristic luxury high-speed train, inspired by the Capitol train from The Hunger Games. One streamlined locomotive with a long pointed bullet nose plus two passenger cars. Glossy pearl-white and silver body, a continuous dark tinted window band along the side, a thin gold accent line under the windows, low skirt that hides the wheels, riding on a single straight track section. Three-quarter front view from slightly above, whole train in frame. Clean light gray gradient background, soft studio lighting, soft shadow under the train. No text, no logos, no people, no film stills. Square 1:1 image.
```

## Prompt 2: the build (attach the image, same text in every chat)

```
The attached image is the reference: a futuristic luxury high-speed train (the Capitol train from The Hunger Games). Rebuild it out of toy building bricks as an animated 3D scene that assembles itself piece by piece.

OUTPUT
One self-contained file, index.html, with inline CSS and JS. Three.js from a CDN is allowed. Nothing else: no models, textures or images, build everything from code. It must open by double-clicking and run smoothly on a normal laptop. Give me the whole file in one code block.

MATCH THE REFERENCE
The long pointed bullet nose, the locomotive plus two passenger cars, the pearl-white and silver body, the dark window band along the side, the thin gold line under the windows, the low skirt over the wheels, the track under the train, the proportions and colors. Match it as closely as bricks allow.

THE PARTS
Use many kinds of toy building elements with real connections, not only plain bricks: bricks and plates of many sizes, smooth tiles for clean flat surfaces, slopes and curved slopes for the nose and roof edges, inverted slopes underneath, transparent dark panels for the windows, transparent clear parts for the headlights, gold and silver tiles for the trim, train wheels on axles, couplings between the cars, a track made of rail pieces and sleepers. Every part sits on studs or in a proper connector, nothing floats or overlaps. Visible studs on top, slightly glossy plastic, no brand logos.

THE ANIMATION (exactly 40 seconds, then it loops from an empty baseplate)
- 0 to 3 s: macro close-up of the first track pieces clicking onto the baseplate, each with a tiny squash and bounce.
- 3 to 30 s: the camera pulls back and slowly orbits while the train builds itself in a logical order: track, wheels and chassis, floor, side walls, window band, nose, roof, trim, couplings. Parts drop in from above, rotate into place and snap with a small bounce. Several parts are in the air at once and the pace speeds up toward the end.
- 30 to 40 s: the finished train: headlights turn on, the windows glow warm from inside, the train rolls forward a little on the track, the camera does a slow low hero orbit, then holds.
- A small counter in a corner counts every placed part, for example "parts: 1,248". Also log the total part count to the console.
- Keyframed animation only: every part's motion is a pure function of time. No physics engine, no randomness. The URL parameter ?t=20 freezes the animation at that second.

FRAME AND LOOK
A fixed 1:1 square canvas centered in the window, black around it. Soft studio lighting with soft shadows and a clean light gray gradient background, like a real toy photographed in a studio. Press H to hide the counter. No other UI.

HOW TO WORK
First plan the train as a list of parts on the stud grid in code (type, size, color, position, rotation, build order), then animate that list. Write the code carefully and check it by reading. Do not stop halfway: give me the complete file.
```

Tip: ask for a vehicle, a building or an object. Some models refuse to build famous characters.

## My result

| | Opus 5.5 | Astra 6.2 | Neon 4 |
|---|---|---|---|
| Time | 8 min | 9 min | 8 min |
| Parts at the end | 1,612 | 1,024 | 817 |
| Closest to the photo | yes: pointed nose with dark glass, lit headlight, glowing windows, gold line | whole train with nose and gold line, but the camera stays far away and the windows stay dark | gold line and seats in the windows, but the camera stays at the side and never shows the nose |

All three files ran with no console errors. One run each. Yours will look different.

## How to run it

1. Save the code as `train.html` (Save as type: All files) and double-click it.
2. `?t=20` at the end of the address freezes second 20. Press H to hide the counter.

---

[All prompts](README.md) · [@lateascent on X](https://x.com/lateascent)
