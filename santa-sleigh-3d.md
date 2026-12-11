# Santa over New York: one prompt, two AIs

A 3D Christmas scene in one HTML file. Santa's sleigh, nine galloping reindeer and a snowy Manhattan, all built from code. I gave the same prompt to Claude and ChatGPT at the same time.

> Works in: Claude Opus 5.5, GPT-6.2-Astra (any model that writes HTML) · Mode: builds a file, nothing else · Added: 08.12.2026

![Claude Opus 5.5 on top, GPT-6.2-Astra below](assets/santa.gif)

## The prompt

```
Build one self-contained index.html with three.js from a CDN: Santa's sleigh flying over New York at night on Christmas Eve. Santa sits in a red sleigh full of presents, pulled by nine reindeer with harnesses, the lead one has a glowing red nose. The reindeer legs gallop and the sleigh banks as it turns. Below: a snowy Manhattan with lit windows, the Empire State Building, a big decorated tree. A huge moon, falling snow, a trail of golden sparkles, presents dropping toward the roofs. Everything is moving and fully built from the very first frame. 15-second loop: 0-5 s side view past the moon, 5-10 s orbit to the front of the reindeer, 10-15 s fly low between the buildings. Model everything in code, no external models, images or fonts, no logos. 16:9, smooth. Support ?t=SECONDS to freeze a frame.
```

In a normal chat, add one line at the end: `Reply with only the full code.`

## My result

I ran it in T3 Code: one referee thread sent the exact same text to both models, high reasoning, no self-testing, no fixes.

| | Claude Opus 5.5 | GPT-6.2-Astra |
|---|---|---|
| Time | 26 min | 11 min |
| File | 66 KB, 1,112 lines | 30 KB, 602 lines |
| Reindeer | 9, galloping, red nose | 9, galloping, red nose |
| Best part | the city: Empire State against the moon, gold sparkle trail, a dive down the avenue | a big, readable Santa, and the camera swings to the front of the team |
| Weak part | Santa stays tiny in most shots | thin sparkle trail, flies over a wide street, not between buildings |

Both files opened with no errors on the first try. One run, one prompt. Yours will look different.

## How to run it

1. Copy the code from the chat.
2. Paste it into Notepad and save it as `santa.html` (Save as type: All files).
3. Double-click the file. It needs internet once to load three.js.
4. Add `?t=7` to the end of the address to freeze any second.

---

[All prompts](README.md) · [@lateascent on X](https://x.com/lateascent)
