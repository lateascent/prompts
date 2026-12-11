# Turn a key you never press into a Claude button (Windows)

Right Ctrl, Insert, Scroll Lock: one press and the Claude desktop app comes up. 3 minutes, no code, no API key.

> Works on: Windows with the Claude desktop app · Tools: a desktop shortcut + Microsoft PowerToys (free) · Added: 29.11.2026

## Steps

1. Press Win+R, type `shell:AppsFolder`, press Enter. Right-click Claude, choose Create shortcut, Yes. It goes to your desktop.
2. Right-click that shortcut, Properties, click "Shortcut key" and press C. You get Ctrl+Alt+C. Keep the shortcut on the desktop.
3. Install PowerToys from the Microsoft Store, open Keyboard Manager, turn it on, choose Remap a key.
4. Left side: Right Ctrl (or any key you never use). Right side: Ctrl+Alt+C. OK.
5. Press the key. Claude comes up.

## My result

Claude pops up about 3 seconds after I press the key. I copied my last post, hit the key, pasted it and asked for 3 bullets. The summary was there in about 5 seconds.

## Undo

PowerToys, Keyboard Manager, delete the remap. Delete the desktop shortcut.

---

[All prompts](README.md) · [@lateascent on X](https://x.com/lateascent)
