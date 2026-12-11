# Is your browser ready for post-quantum locks?

On 3.12 eight tech companies (Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, Oracle) signed one statement: move to post-quantum encryption as soon as possible. This is a 2-step check of your own browser. No prompt needed.

> Works on: Chrome, Edge, any phone browser · Mode: read-only, nothing to install · Added: 03.12.2026

## Check it in 2 steps

1. Open **pq.cloudflareresearch.com** on any device. It tells you right away if your browser uses post-quantum key exchange.
2. On desktop Chrome or Edge: open a site, press F12, go to the Security tab, refresh, look at Connection. `X25519MLKEM768` means yes. Plain `X25519` means not yet.

## My result

- Cloudflare's page says my Chrome is "post-quantum secure" on my laptop and my phone.
- 6 of 7 sites I use every day already use X25519MLKEM768. The one that doesn't is a streaming site, still on plain X25519.

## Honest limit

This only checks how your browser and the site agree on keys. It doesn't mean anything got hacked, and it says nothing about passwords or accounts. What to do: update your browser, and ignore any "your bank got hacked, click here" message.

---

[All prompts](README.md) · [@lateascent on X](https://x.com/lateascent)
