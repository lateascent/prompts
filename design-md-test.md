# One DESIGN.md file: before and after

Same website prompt in two new Gemini chats. The second chat also got a free DESIGN.md file from Google's public examples. Same model, different look.

> Works in: Gemini 4 Neon (any chat model that writes HTML) · Mode: builds a file, the form sends nothing · Added: 04.12.2026

![Without DESIGN.md (left) and with it (right)](assets/design-md.png)

## The prompt (both chats)

```
Make a one-page booking website for a small barbershop called "Fade Lab". One HTML file with the CSS and JavaScript inside, no external libraries or images. Include: a header with the name and a phone number, 3 services with prices, a booking form (name, service, date, time) that shows a confirmation message on submit and sends nothing, opening hours, and a footer. It must look good on a phone. Reply with only the full code.
```

## Adding the DESIGN.md (second chat only)

1. Open Google's example: [github.com/google-labs-code/design.md, examples/atmospheric-glass/DESIGN.md](https://github.com/google-labs-code/design.md/blob/main/examples/atmospheric-glass/DESIGN.md)
2. Click Raw, select all, copy.
3. New chat: paste the prompt above, then the line `Follow this DESIGN.md exactly.`, then paste the file.

## My result

- The file turned black and gold into a blue-purple glass look with round white buttons. That chat also added an "open today" badge and a full confirmation card.
- Worse: the small grey labels are harder to read on the purple, and the page got about 20% longer on a phone.
- Both booking forms worked on the first try. 4 minutes.

## How to run it

Save the code as `site.html` (Save as type: All files) and double-click it. The form shows a message and sends nothing.

---

[All prompts](README.md) · [@lateascent on X](https://x.com/lateascent)
